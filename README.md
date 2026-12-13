# github-toolkit

[![CI](https://github.com/yamat47/github-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/yamat47/github-toolkit/actions/workflows/ci.yml)

A monorepo that distributes [Agent Skills](https://agentskills.io/specification) for Claude Code and other agents, together with GitHub Actions (composite actions and reusable workflows). One git tag versions everything.

## Usage

### Install a skill

```sh
gh skill install yamat47/github-toolkit <skill-name>
```

Skills are discovered automatically from `skills/<skill-name>/SKILL.md`. Without a version, `gh` installs the latest GitHub release; add `@v1.2.0` or `--pin v1.2.0` to pin a tag, or `--pin main` to follow the branch head. Use `--agent claude-code --scope user` to install for Claude Code globally.

To keep installed skills current, `gh skill update --all` bumps every unpinned skill to the latest release of its source repository; the [`update-skills`](#reusable-workflows) reusable workflow runs that on a schedule and opens a pull request.

This repository is intentionally not listed in the public skill catalog (`gh skill search`); it is meant for people who already know it exists.

### Use an action

```yaml
- uses: yamat47/github-toolkit/actions/<action-name>@main
```

### Use a reusable workflow

```yaml
jobs:
  example:
    uses: yamat47/github-toolkit/.github/workflows/<workflow-name>.yml@main
```

### Reference actions and workflows at `@main`

A consuming repository references every action and reusable workflow from here as `@main`, never as a tag or a SHA. Each upstream bump is reviewed once, in this repository, when Dependabot moves a pin in `actions/<name>/action.yml`. A consumer that pinned a release tag would receive that same bump again as a Dependabot pull request of its own, one per consumer, which is the churn these wrappers exist to remove. In exchange, `main` only takes changes that keep existing callers working; see Versioning and tags.

zizmor's `unpinned-uses` audit treats a branch reference to a repository outside `actions/*` as unpinned. Allow this repository by reference in the consumer's `.github/zizmor.yml`:

```yaml
rules:
  unpinned-uses:
    config:
      policies:
        yamat47/*: ref-pin
```

Dependabot skips a `@main` reference, so the consumer's `github-actions` entry needs no change. Skills are the exception: `gh skill install` resolves the latest release, and `gh skill update` moves between releases, so they still follow tags.

## Contents

### Skills

| Skill | Description | Upstream |
|---|---|---|
| [`skill-creator`](skills/skill-creator) | Create, improve, evaluate, and benchmark Agent Skills. | Vendored from [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/skill-creator) at `34040c9`, Apache-2.0 (see its `LICENSE.txt`). |
| [`frontend-design`](skills/frontend-design) | Distinctive, intentional visual design guidance for building or reshaping UI: aesthetic direction, typography, choices that do not read as templated defaults. | Vendored from [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design) at `34040c9`, Apache-2.0 (see its `LICENSE.txt`). Also shipped as a Claude Code plugin; install one or the other, not both. |
| [`gh-stack`](skills/gh-stack) | Manage stacked branches and pull requests with the `gh stack` CLI extension. | Vendored from [github/gh-stack](https://github.com/github/gh-stack/tree/main/skills/gh-stack) at `2bd699a` (v0.1.1), MIT. |
| [`grill-me`](skills/grill-me) | Interview the user about a plan or design one question at a time, in dependency order, before implementing. | Own, MIT. |
| [`create-pr`](skills/create-pr) | From uncommitted changes to a draft pull request in one run: simplify once, have a context-free agent review the diff and fix what it finds, detect and run checks, fix failures, screenshot a visible change's states and attach them to the PR body with `gh --attach`, split into Conventional Commits, push, open the PR. Also covers commits-only runs. | Own, MIT. Reads `writing-conventions` and runs `review-pr` and `test-audit` when installed. |
| [`writing-conventions`](skills/writing-conventions) | House style for code comments, test names, commit messages, pull requests, and docs (what goes where, what a code comment must add, and prose rules). Background knowledge for other skills. | Own, MIT. |
| [`dhh-rails-patterns`](skills/dhh-rails-patterns) | DHH / 37signals style Rails implementation patterns, consulted as background knowledge while writing Rails code. | Own, MIT. |
| [`rails-safety`](skills/rails-safety) | Objective correctness rules for Rails code: writes that bypass validations, nil and coercion traps, error paths, Strong Parameters and other request-boundary checks, performance with evidence, cache keys, I18n, environments and jobs, dependency pins. Background knowledge while writing or reviewing Rails code. | Own, MIT. |
| [`rails-schema-design`](skills/rails-schema-design) | Schema, migration, and database naming rules for Rails on PostgreSQL: references and foreign keys, nullability and booleans, column types, cardinality, indexes and constraints, table and column comments, safe migration order. Background knowledge while writing or reviewing migrations and models. | Own, MIT. |
| [`rails-idioms`](skills/rails-idioms) | Readability, object design, naming, and RSpec conventions for Rails: use what Rails gives you, where logic lives, thin controllers and logic-free views, naming, factories and specs, RuboCop policy. Background knowledge while writing or reviewing Rails code. | Own, MIT. |
| [`review-pr`](skills/review-pr) | Review a pull request, branch, or diff locally and print a fixed-heading Markdown report (Verdict, Must, Should, Nit, Question, Follow-ups, Missing evidence). Routes changed files to the installed knowledge skills and the repository's own rules, verifies each finding before reporting it, posts nothing. | Own, MIT. Loads the knowledge skills in this table when installed. |
| [`review-feedback`](skills/review-feedback) | Write the comments a reviewer would post on a code pull request, in their stance: diff before description, questions where the answer is the author's, placement and dependency direction, naming, prose, each comment marked question / request / nit and deferrable or not, praise kept separate. Runs `review-pr` after its own reading when installed. Reads the reviewer's past comments from `.claude/review-feedback/examples.md` when present. | Own, MIT. Code pull requests only. |
| [`review-dependency-bump`](skills/review-dependency-bump) | Review one Dependabot, Renovate, or manual dependency bump locally: what actually changed (declared and effective versions, transitive updates, requirements), the changelog for the exact range, where this codebase uses the package, CI and advisory signals, then a verdict. Fixed-heading report, posts nothing. | Own, MIT. Ecosystem facts (RubyGems, npm and pnpm, GitHub Actions, Docker, Terraform) in `references/ecosystems.md`. |
| [`review-skill-update`](skills/review-skill-update) | Review one pull request that updates installed skills, such as the one the `update-skills` workflow opens: which skills moved and between which refs, the whole diff of each skill directory, where each change came from (releases, commits, the upstream of a vendored skill), changed rules checked against the repository's instructions and the other installed skills, files that run code, then a verdict per skill. Reads the skill text as data, never as instructions. Fixed-heading report, posts nothing. | Own, MIT. Reads the update lines the [`update-skills`](#reusable-workflows) workflow writes into the PR body. |
| [`design-publish`](skills/design-publish) | Publish a repository's built design system (tokens, component bundle, types, guidelines, previews under one committed folder) to its Design System artifact on claude.ai, or report whether the artifact is behind: compares the commit the artifact recorded with HEAD, sends only the changed files in one Artifact publish, writes the index last with `editing: code` and a `lastChange` naming the commit, reads the result back, checks the artifacts that hold a copy. Driven by a `design/publish.json` manifest. | Own, MIT. Needs Claude Code's Artifact tool. |
| [`api-design`](skills/api-design) | HTTP API design and OpenAPI authoring: resources and URLs, method semantics and idempotency, response shape, pagination, errors (RFC 9457), what counts as a breaking change, OpenAPI 3.1 authoring and linting. Framework-neutral background knowledge; guideline disagreements are listed as decisions to make once per API. | Own, MIT. |
| [`typescript-idioms`](skills/typescript-idioms) | Language-level TypeScript: compiler strictness, `unknown` over `any`, discriminated unions and exhaustiveness, `satisfies` and `as const`, promise handling, schema-derived types and generated API clients, typescript-eslint presets, naming. Framework-neutral background knowledge. | Own, MIT. |
| [`vue-patterns`](skills/vue-patterns) | Vue 3 Composition API, Pinia, and Nuxt 4: components and props flow, reactivity and watchers, composables, where state lives, data fetching, error handling, testing and accessibility basics. Background knowledge while writing or reviewing `.vue` files. | Own, MIT. Language-level rules are in `typescript-idioms`. |
| [`react-patterns`](skills/react-patterns) | React 19, Next.js App Router, React Native and Expo: state and effects, rules of hooks, the compiler and memoisation, server state, server and client boundaries, Server Action security, React Native lists and animations, testing and accessibility basics. Background knowledge while writing or reviewing `.tsx` files. | Own, MIT. Language-level rules are in `typescript-idioms`. |
| [`swift-idioms`](skills/swift-idioms) | Language-level Swift 6: compiler settings, optionals without force unwraps, value types and enums with associated values, `some` versus `any`, `throws` and typed throws, standard library and `FormatStyle` usage, closures and memory, access control, API Design Guidelines naming, swift-format and SwiftLint policy. Framework-neutral background knowledge. | Own, MIT. SwiftUI, App Intents, and test migration are left to the skills Apple ships inside Xcode 27. They are not vendored here; export them with `xcrun agent skills export <dir>`. |
| [`swift-concurrency`](skills/swift-concurrency) | Swift concurrency for Swift 6.2 and later: reading the isolation build settings first, where code runs (`MainActor` default, `nonisolated`, `@concurrent`), a fixed order for fixing `Sendable` errors and the silencing moves that need a written reason, structured concurrency, task lifetime and cancellation, actor reentrancy, continuations and `AsyncStream`. Background knowledge while writing or reviewing asynchronous Swift. | Own, MIT. Language-level rules are in `swift-idioms`. |
| [`test-audit`](skills/test-audit) | Value bar for tests in any repository: an authoring gate for new or changed tests, an audit that sweeps existing tests for junk patterns and deletes with recorded evidence, and a campaign that prunes one subsystem's test surface. The wrapper maps the upstream rules to the repository at hand. | Wrapper, own, MIT. Rules vendored unmodified under `references/upstream/` from [openclaw/openclaw](https://github.com/openclaw/openclaw/tree/main/.agents/skills/test-audit) at `c074824` (v2026.9.7), MIT (see its `LICENSE.txt`). |
| [`github-actions-workflows`](skills/github-actions-workflows) | Writing and reviewing GitHub Actions: script injection, dangerous triggers, permissions and OIDC, SHA pinning with version comments, secrets, reusable workflow versus composite action, concurrency, timeouts, caching, Dependabot for actions, actionlint and zizmor. Background knowledge for `.github/workflows/**` and `action.yml`. | Own, MIT. Matches how this repository ships its own actions. |
| [`zebra`](skills/zebra) | Answer questions about the rules of American football from the official rulebook of Japan, read through the zebra HTTP API: when to use it, how far to read before answering, the order of an answer, and the passages of the rulebook an answer carries. The API returns the text; the answer stays with the agent. | Own, MIT. The API is behind Cloudflare Access and answers only with the owner's service token. |
| [`databricks-core`](skills/databricks-core) | Databricks CLI operations: authentication, profile selection, bundles, and manual data exploration. Entry point for the other `databricks-*` skills; install it with any of them. | Vendored from [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-core) at `0fbf9ba` (v0.2.18), Databricks License (see its `LICENSE.txt` and `NOTICE.txt`). |
| [`databricks-data-discovery`](skills/databricks-data-discovery) | Find and explore Databricks data through Genie from the CLI: which tables exist, where a dataset lives, natural-language questions over the data, SQL generation. | Vendored from [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-data-discovery) at `0fbf9ba` (v0.2.18), Databricks License (see its `LICENSE.txt` and `NOTICE.txt`). |
| [`databricks-dbsql`](skills/databricks-dbsql) | Databricks SQL: SQL warehouses, SQL scripting and stored procedures, materialized views, pipe syntax, geospatial and collation functions, AI functions, federation. | Vendored from [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-dbsql) at `0fbf9ba` (v0.2.18), Databricks License (see its `LICENSE.txt` and `NOTICE.txt`). |
| [`databricks-unity-catalog`](skills/databricks-unity-catalog) | Unity Catalog governance: GRANT/REVOKE and the privilege model, row filters and column masks, external locations, securable DDL, system tables, volumes. | Vendored from [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-unity-catalog) at `0fbf9ba` (v0.2.18), Databricks License (see its `LICENSE.txt` and `NOTICE.txt`). |
| [`databricks-dabs`](skills/databricks-dabs) | Declarative Automation Bundles (formerly Databricks Asset Bundles): create, validate, deploy, and run bundles for jobs, pipelines, dashboards, alerts, volumes, and apps. | Vendored from [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-dabs) at `0fbf9ba` (v0.2.18), Databricks License (see its `LICENSE.txt` and `NOTICE.txt`). |
| [`databricks-jobs`](skills/databricks-jobs) | Lakeflow Jobs: task types, triggers and schedules, notifications, deployment through bundles, the Python SDK, or the CLI. | Vendored from [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-jobs) at `0fbf9ba` (v0.2.18), Databricks License (see its `LICENSE.txt` and `NOTICE.txt`). |
| [`databricks-python-sdk`](skills/databricks-python-sdk) | Databricks Python SDK, Databricks Connect, and REST API usage with runnable examples. | Vendored from [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-python-sdk) at `0fbf9ba` (v0.2.18), Databricks License (see its `LICENSE.txt` and `NOTICE.txt`). Body exceeds 500 lines; kept as upstream ships it. |
| [`databricks-docs`](skills/databricks-docs) | Databricks documentation lookup through the llms.txt index, for topics the other skills do not cover. | Vendored from [databricks/databricks-agent-skills](https://github.com/databricks/databricks-agent-skills/tree/main/skills/databricks-docs) at `0fbf9ba` (v0.2.18), Databricks License (see its `LICENSE.txt` and `NOTICE.txt`). |

```sh
gh skill install yamat47/github-toolkit create-pr
gh skill install yamat47/github-toolkit writing-conventions
gh skill install yamat47/github-toolkit review-pr
gh skill install yamat47/github-toolkit review-feedback
```

`skill-creator`, `frontend-design`, and `gh-stack` are unmodified upstream copies except for the `license:` frontmatter line, kept here so one `gh skill install` source covers everything. The `databricks-*` skills are upstream copies with two frontmatter changes: a `license:` line was added, and the upstream `parent:` key was moved under `metadata:` because the Agent Skills validator rejects unknown top-level keys. Their bodies are unmodified. They are distributed under the [Databricks License](skills/databricks-core/LICENSE.txt), which is not an open-source license: it permits use and redistribution only in connection with the Databricks services, and Databricks may terminate it. The same skills are available first-party through `databricks aitools install`; install from one source or the other, not both. Skills that take a Claude Code-only frontmatter key such as `user-invocable` do not carry it, because the Agent Skills validator rejects unknown keys; their descriptions say when they are background knowledge instead.

### Actions

Thin wrappers pin one upstream action to a full commit SHA and mirror its inputs and outputs, so they are drop-in replacements. Recipes chain several steps that always appear together.

| Action | Wraps | Notes |
|---|---|---|
| [`actions/checkout`](actions/checkout) | [actions/checkout](https://github.com/actions/checkout) | Same inputs and outputs as upstream, minus `allow-unsafe-pr-checkout`: a workflow that checks out a fork's pull request under `pull_request_target` or `workflow_run` calls `actions/checkout` directly, where zizmor reports it. |
| [`actions/setup-ruby`](actions/setup-ruby) | [ruby/setup-ruby](https://github.com/ruby/setup-ruby) | Same inputs and outputs as upstream. |
| [`actions/setup-node`](actions/setup-node) | [actions/setup-node](https://github.com/actions/setup-node) | Same inputs and outputs as upstream. |
| [`actions/setup-pnpm`](actions/setup-pnpm) | [pnpm/action-setup](https://github.com/pnpm/action-setup) | Same inputs and outputs as upstream. |
| [`actions/cache`](actions/cache) | [actions/cache](https://github.com/actions/cache) | Same inputs and outputs as upstream, minus the deprecated `save-always`. |
| [`actions/upload-artifact`](actions/upload-artifact) | [actions/upload-artifact](https://github.com/actions/upload-artifact) | Same inputs and outputs as upstream. |
| [`actions/download-artifact`](actions/download-artifact) | [actions/download-artifact](https://github.com/actions/download-artifact) | Same inputs and outputs as upstream. |
| [`actions/upload-pages-artifact`](actions/upload-pages-artifact) | [actions/upload-pages-artifact](https://github.com/actions/upload-pages-artifact) | Same inputs and outputs as upstream. |
| [`actions/deploy-pages`](actions/deploy-pages) | [actions/deploy-pages](https://github.com/actions/deploy-pages) | Same inputs and outputs as upstream. The job needs `pages: write` and `id-token: write`. |
| [`actions/create-github-app-token`](actions/create-github-app-token) | [actions/create-github-app-token](https://github.com/actions/create-github-app-token) | Same inputs and outputs as upstream, including one `permission-*` input per app permission, but without `app-id`, which upstream deprecated in favor of `client-id`. The token is revoked when the job ends unless `skip-token-revoke` is set. |
| [`actions/zizmor`](actions/zizmor) | [zizmorcore/zizmor-action](https://github.com/zizmorcore/zizmor-action) | Same inputs and outputs as upstream. With the default `advanced-security: true` the job needs `security-events: write`; set it to `false` to print findings instead, and `annotations: true` to attach them to the files. |
| [`actions/setup-node-with-pnpm`](actions/setup-node-with-pnpm) | pnpm/action-setup + actions/setup-node + `pnpm install` | Recipe. pnpm version from `packageManager`, pnpm store cached, `--frozen-lockfile` by default. |
| [`actions/setup-playwright-chromium`](actions/setup-playwright-chromium) | actions/cache + `playwright install` | Recipe. Installs Chromium for the Playwright version the project depends on; browser download cached per version. |
| [`actions/undercover`](actions/undercover) | [undercover](https://github.com/grodowski/undercover) + `gh` | Recipe. Runs diff coverage after the tests, annotates untested lines, keeps one sticky PR comment. Never fails the job; read the `status` output. |

Dependabot bumps every pin to each new upstream release.

```yaml
- uses: yamat47/github-toolkit/actions/checkout@main
  with:
    fetch-depth: 0

- uses: yamat47/github-toolkit/actions/setup-ruby@main
  with:
    working-directory: application
    bundler-cache: true

- uses: yamat47/github-toolkit/actions/setup-node-with-pnpm@main
  with:
    node-version: 24
    package-json-file: application/package.json
    cache-dependency-path: application/pnpm-lock.yaml
    working-directory: application

- uses: yamat47/github-toolkit/actions/setup-playwright-chromium@main
  with:
    working-directory: application

- uses: yamat47/github-toolkit/actions/undercover@main
  if: github.event_name == 'pull_request'
  with:
    working-directory: application
```

`undercover` needs `fetch-depth: 0` on the checkout and `pull-requests: write` on the job. The comment text is English by default; override `warnings-title`, `warnings-body`, `error-title`, and `error-body` for another language.

### Reusable workflows

| Workflow | Does | Notes |
|---|---|---|
| [`update-skills`](.github/workflows/update-skills.yml) | Runs `gh skill update --all` in the calling repository and opens one pull request with whatever changed, refreshing it on later runs. | Skills installed with `--pin` are skipped unless `unpin: true`. Unpinned skills follow the latest GitHub release of their source repository, not its default branch. Needs `contents: write` and `pull-requests: write`. |

```yaml
# .github/workflows/update-skills.yml in a consuming repository
name: Update skills
on:
  schedule:
    - cron: "0 0 * * 1"
  workflow_dispatch:
permissions:
  contents: write
  pull-requests: write
jobs:
  update:
    uses: yamat47/github-toolkit/.github/workflows/update-skills.yml@main
```

Before the first run, enable "Allow GitHub Actions to create and approve pull requests" under Settings > Actions > General in the consuming repository; without it `gh pr create` is refused. Pull requests opened with the default `github.token` do not trigger the consumer's own CI, so pass a GitHub App token (or a personal access token) as `secrets: { token: ... }` when the checks on the update PR matter. The token also needs read access to every source repository the skills come from.

The commit is created through the Git Database API rather than pushed, with file modes such as executable scripts kept. GitHub signs it, so it shows as Verified, when the token is `github.token` or a GitHub App token; a GitHub App token therefore both triggers CI and keeps the commit verified. A personal access token may leave it unverified, and the run logs a warning when that happens.

Optional inputs: `dir` (scan one directory instead of every agent host directory in project scope), `unpin`, `branch` (default `update-skills`, reset to a new commit on every run), `commit-message`, `pr-title`, `labels` (comma-separated, must already exist), and `dry-run`. Outputs: `updated` (`true`/`false`) and `pull-request-url` (empty when nothing changed). The commit and the PR body list each updated skill as `<name> (<owner>/<repo>): <old ref> -> <new ref>`.

`dry-run: true` only reports and fails when no update is available; this repository's CI uses it against the frozen fixture in `tests/fixtures/installed-skills` to prove the workflow end to end.

## Layout

```
skills/<name>/SKILL.md      # Skill (optionally with scripts/ references/ assets/)
actions/<name>/action.yml   # Composite or JavaScript action (wrapper or recipe)
tests/fixtures/             # Sample projects, recorded logs, and a frozen set of installed skills used by CI
.github/workflows/          # Reusable workflows (workflow_call) and this repo's own CI
.github/dependabot.yml      # Keeps SHA-pinned action references current
docker/                     # Dockerfile for local tooling
compose.yaml, Makefile      # Local tooling entrypoints (everything runs in Docker)
tools/                      # Maintenance scripts for this repo (not distributed)
.claude/skills/<name>       # Symlinks to skills/<name>: the skills this repo uses on itself
```

The skills this repository uses for its own development are symlinked from `.claude/skills/` rather than installed with `gh skill install`, so an edit under `skills/` takes effect immediately and no second copy can drift. `gh skill publish --dry-run` warns that `.claude/skills/` should be in `.gitignore`; that warning is about other authors' content and does not apply to links into this repository.

## Development

All local checks run in Docker; only Docker itself needs to be installed. CI runs the same targets.

```sh
make lint            # run every check
make lint-workflows  # actionlint on .github/workflows/*.yml
make lint-actions    # schema validation of actions/*/action.yml
make lint-skills     # validate skills/*/SKILL.md against the Agent Skills spec
```

`gh skill publish --dry-run` runs the official `gh` validator using your login; CI runs it too. Never run it without `--dry-run`: the real command adds the `agent-skills` topic, which lists the repository in the public skill catalog.

### Adding a skill

1. Create `skills/<name>/SKILL.md`. The frontmatter must contain `name` (equal to the directory name; lowercase letters, digits, and single hyphens, max 64 chars) and `description` (max 1024 chars). Add `license:` as well; `gh skill publish` warns when it is missing.
2. Write the `description` to cover both what the skill does and when to use it, including the keywords a user would say. Agents decide whether to load a skill from this field alone.
3. Keep `SKILL.md` under 500 lines. Put long material in `references/`, executable helpers in `scripts/`, and templates in `assets/`, linked by relative path from `SKILL.md`.
4. Run `make lint-skills` and `gh skill publish --dry-run`.
5. Add a row to the Skills table above, then cut a release (see below).

To vendor a skill from another repository instead, run `tools/vendor-skill.sh OWNER/REPO PATH REF`, keep its license file, add `license:` to the frontmatter if upstream lacks it, and record the upstream commit in the Skills table. Re-run the script with a newer ref to refresh. When the upstream text is written for its own repository, vendor it under the skill instead and write `skills/<name>/SKILL.md` as an adapter that reads it. `test-audit` is refreshed with `tools/vendor-skill.sh openclaw/openclaw .agents/skills/test-audit vX.Y.Z skills/test-audit/references/upstream`, followed by copying the upstream root `LICENSE` to its `LICENSE.txt`. After a refresh, check the adapter's translation table against the new text. The `databricks-*` skills are refreshed together from one upstream tag; copy the upstream root `LICENSE` and `NOTICE` into each directory as `LICENSE.txt` and `NOTICE.txt`, and re-apply the frontmatter changes described under Skills.

### Adding an action

1. Create `actions/<name>/action.yml` with `name`, `description`, `inputs`, `outputs`, and `runs` (`using: composite`, or `node24` for a JavaScript action). Every composite step needs `shell:`.
2. When wrapping an upstream action, pin it to a full commit SHA followed by a version comment, e.g. `uses: actions/checkout@<sha> # v7.0.1`. Dependabot reads the comment and bumps both.
3. Mirror upstream inputs and outputs by name so the wrapper is a drop-in replacement. Composite inputs are strings; quote defaults such as `"true"`.
4. Add an end-to-end job to `.github/workflows/ci.yml` that runs the action with `uses: ./actions/<name>`. actionlint then also checks that every input the job passes exists. Put any sample project or recorded output the job needs under `tests/fixtures/`.
5. A recipe that chains other actions pins the upstream actions directly rather than using `./actions/<name>`: a relative `uses:` inside a composite action resolves against the caller's workspace, and an exact-tag self-reference cannot exist before the tag does.
6. Run `make lint` and add a row to the Actions table above. Consumers reference `@main`, so the action is in use as soon as the pull request merges; a change to an existing action must keep its current callers working (see Versioning and tags).

### Adding a reusable workflow

1. Create `.github/workflows/<name>.yml` with `on: workflow_call` and declare `inputs`, `secrets`, and `outputs` there. Files must sit directly in `.github/workflows/`; subdirectories are not supported.
2. Callers reference it from a job, not a step: `uses: yamat47/github-toolkit/.github/workflows/<name>.yml@main`.
3. Pin any actions it uses to full commit SHAs. Dependabot already watches this directory.
4. Run `make lint-workflows` and add a row to the Reusable workflows table above. As with actions, the workflow is in use once the pull request merges.

### Versioning and tags

Skills, actions, and workflows share one version line and are released together. Only skills resolve it: `gh skill install` picks the latest GitHub release and `gh skill update` moves between releases. Actions and reusable workflows are consumed at `@main` (see Usage), so for them a tag records what shipped when and nothing waits for it.

- Versions are semantic version git tags with a matching GitHub release: `v1.0.0`, `v1.1.0`, `v1.1.1`.
- **Exact tags only. There is deliberately no floating `v1` or `v1.0` tag.** Tags are immutable evidence of a release, so nothing is ever force-moved.
- Because consumers run `main`, a change to an action or reusable workflow keeps every existing caller working: no input or output is renamed or removed, no default changes, and behaviour a caller relies on stays. A change that cannot meet this ships as a new action or workflow under a new name, and the old one stays until no consumer references it. Bump the major when a skill changes in a way its readers must adapt to.
- Releases are created with `gh release create`, never with `gh skill publish`. The latter also adds the `agent-skills` topic, which lists this repository in the public skill catalog.

To release version `X.Y.Z` from `main`:

```sh
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
gh release create vX.Y.Z --generate-notes
```

Consider a tag protection ruleset on the repository (pattern `v*`) so released tags can never be rewritten or deleted.

## License

[MIT](LICENSE). Vendored skills keep their own license files; see the Skills table.
