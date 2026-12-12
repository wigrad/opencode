# Wigrad CLI fork

This repo is a fork of anomalyco/opencode. It exists to ship a
Wigrad-branded terminal agent. The Wigrad product code stays in
the wigrad monorepo. This fork holds the terminal UI and the CLI
only. Chat in the wigrad monorepo stays the source of truth for
model, route, effort, and plan rules. When the two drift, chat
wins and this fork follows by hand.

Upstream base for the first Wigrad release:

- Upstream SHA: ee7857ea7c0c569e6ba5d7074aba6341f95fc6f1
- Upstream subject: feat(schema): add go_onboarding flag (#70435)
- Fork branch: wigrad

Record the upstream SHA in the release note for every release.
Update the SHA above when the wigrad branch moves to a new base.

## Branch strategy

- `wigrad` is the only long-lived fork branch. All Wigrad changes
  land there, in small named patches.
- `upstream` is a remote that points at anomalyco/opencode.
  Never commit Wigrad work to an upstream branch.
- Keep the Wigrad diff small and in few files. Prefer string and
  display changes over structural changes. A small diff makes
  upstream merges boring.
- Internal package names stay unchanged. Packages keep their
  upstream names (for example `@opencode/cli`, `@opencode/tui`)
  and their workspace layout. Only product and display names
  change. The binary name also stays as upstream ships it for
  now. Renaming it is a later, separate patch.
- Do not edit generated or vendored code to rebrand. Fix brand
  at the entrypoint, help text, terminal title, and TUI header
  spots only.

## How to sync with upstream

```sh
git fetch upstream
git checkout wigrad
git merge upstream/dev
```

Fix conflicts in favour of keeping upstream behaviour, then
reapply the small Wigrad brand patch on top. Run the checks
below before pushing. Push only to origin, branch wigrad:

```sh
git push origin wigrad
```

Merge on a regular cadence. Do not let the fork drift for
months. After each merge, update the upstream SHA at the top
of this file to the new upstream/dev head in the same commit
or the next one.

## Brand patch in this fork

The first patch is kept deliberately small:

- `packages/cli/src/commands/commands.ts`: the root help text
  reads "Wigrad CLI command line interface". The command name
  is unchanged, so usage lines still parse as before.
- `packages/tui/src/logo.ts`: the home screen wordmark now
  reads WIGRAD. The small `go` mark is unchanged. It names an
  upstream plan, not this product.
- `packages/tui/src/app.tsx` and
  `packages/tui/src/mini/runtime.lifecycle.ts`: the terminal
  title fallback reads "Wigrad CLI" instead of the upstream
  product name.
- `packages/tui/src/attention.ts`: the default notification
  title reads "Wigrad CLI".
- `packages/tui/test/app-lifecycle.test.tsx`: title
  expectations follow the new fallback title.

Everything else still says OpenCode where upstream code, APIs,
or services say it. That is on purpose. Provider names,
integration names, config paths, and env var names are not
display strings. Renaming them by search and replace would
break sync and break users.

## Provider binding rules

Chat is the source of truth. The binding rules live in the
wigrad monorepo under `apps/chat/lib/`. This fork will port
them, not invent new ones.

- Models (`lib/models.ts`): the default model, the tool model,
  the fallback list, and what counts as a free model. A free
  model has `free` in its name, a `free` tag, or zero pricing.
  Model ids must pass the same shape check chat uses.
- Routing (`lib/xai.ts`): ids with a slash always go through
  the Vercel AI Gateway (`AI_GATEWAY_API_KEY`). Bare Grok ids
  (for example `grok-4.7`) go through the gateway as
  `xai/<id>` when a gateway key is set. Without a gateway key
  they go direct to xAI (`XAI_API_KEY`, prefix stripped). Ids
  that contain a slash only appear in the model menu when
  `NEXT_PUBLIC_AI_GATEWAY=1` in chat. xAI server tools (web
  search, code execution) run only on xAI models. Tool turns
  on a model that cannot run them use the tool model.
- Efforts (`lib/efforts.ts`): each model has its own effort
  list. Valid levels are `default` (auto), `minimal`, `low`,
  `high`, `xhigh`, and `max`. Normalisation follows chat:
  `minimal` becomes `low` on Grok, `max` becomes `xhigh`, and
  an unsupported level for the chosen model sends nothing.
  Never send an effort the model does not list.
- BYOK: two paths only. One, the user's own provider key in
  their env (for example `XAI_API_KEY`). The user pays the
  provider direct. Two, keys saved in the Wigrad dashboard
  and applied server side through the gateway
  (`providerOptions.gateway.byok` in chat). The CLI must
  never read `PROVIDER_KEY_SECRET`. It must never decrypt
  stored keys. It must never copy the server key table
  locally. Service-role Supabase keys also never belong in
  the CLI. It is a client, on a signed-in user's own access
  only.
- Free gating: the free plan means free models only. Plus, or
  the user's own key, unlocks paid models. This gate must be
  enforced by the Wigrad server, not trusted from the client,
  as soon as requests go through Wigrad. The free set comes
  from the live gateway catalog (zero input and output
  price), cached for an hour, with the name pattern as a
  fallback. See `lib/free-models.ts` in chat.
- Env names mirror chat where chat has one:
  `AI_GATEWAY_API_KEY`, `XAI_API_KEY`, and in the CLI design
  draft `WIGRAD_CLI_MODEL` and `WIGRAD_CLI_EFFORT`. Keys live
  in the environment only. Never commit a real key.

## Not done yet

Intentionally out of scope for the first patch:

- No Wigrad auth or sign-in sync. No device flow, no session
  sync to chat conversations, no token storage design yet.
- No custom Wigrad providers, no gateway wiring, and no BYOK
  wiring in this fork yet. Provider rules above are the spec
  to port, not code that runs here today.
- No binary rename, no package rename, and no config path or
  env var rename. Upstream `opencode` names stay until a
  deliberate patch says otherwise.
- No rebrand of upstream services, plans, or integrations
  (for example OpenCode Console or OpenCode Go strings in
  dialogs and errors). Those name upstream backends.
- No logo redesign beyond the wordmark letters, and no
  change to the small `go` mark.
- No release, signing, or install channel decision. Direct
  downloads, a Homebrew tap, or both is still open.

## Build and checks

The repo uses Bun. The root `package.json` pins
`packageManager` to bun 1.4.4.

```sh
bun install
bun run --cwd packages/cli typecheck
bun run --cwd packages/tui typecheck
```

The full cli build compiles native binaries for every target.
Run it only when you mean to cut a release. A plain
`bun build` of the entrypoint is enough to prove the brand
patch parses.
