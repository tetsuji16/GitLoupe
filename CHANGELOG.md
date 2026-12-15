# Changelog

## 0.4.6

### Fixed

- CI's security audit passes again: updated `@azure/msal-node` (pulled in by `@vscode/vsce`) to a release without the high-severity advisory GHSA-xcx6-jx8p-x3h5.
- The Marketplace publish workflow no longer fails on pushes that do not change the version. It now uses `vsce publish --skip-duplicate`, so it publishes only when the version in `package.json` is not yet on the Marketplace.

### Added

- After publishing from `main`, the publish workflow creates the `v<version>` git tag and a GitHub release with that version's changelog notes and the `.vsix` attached, unless the release already exists.

## 0.4.5

### Changed

- Bumped version to 0.4.5 so the publish workflow's version-gate fires after the `gitloupe-explorer` rename.

### Changed

- Renamed the extension `name` to `gitloupe-explorer` (extension id `tetsuji16.gitloupe-explorer`). Both `gitloupe-vscode` and `gitloupe` were already occupied in the Marketplace, which silently blocked every `vsce publish` attempt — GitLoupe had never actually been published.

## 0.4.3

### Changed

- Bumped version so the automated Marketplace publish workflow actually runs `vsce publish` (the version-gate requires the published commit to differ in version from its parent; the prior 0.4.2 bump was paired with a CI audit failure and a subsequent non-versioning fix commit, which both left the publish step skipped)

## 0.4.2

### Changed

- First Marketplace publication of GitLoupe (the automated `publish-marketplace.yml` workflow now bumps the version so `vsce publish` actually runs; previously the version was unchanged on the publishing commit and the publish step was skipped)

## 0.4.1

### Changed

- Bumped build toolchain: TypeScript 7.0.2, `@vscode/test-electron` 3.1.0, `@types/node` 26, and GitHub Actions `checkout`/`setup-node` to v7 (all verified to build, test, and package cleanly)

## 0.4.0

### Changed

- The commit graph now uses Git's own `git log --graph` column assignment, so lane packing matches GitLens pixel-for-pixel (verified against `git` on linear, merge, diamond, two-branch, octopus, and criss-cross topologies plus random repositories)
- Switched the graph ordering to `--date-order` (newest first) to match the GitLens commit-graph layout
- Centralized repository path validation in `security.ts` so file-at-revision and working-tree paths are bounded by the repository root
- Extracted the graph lane layout into a pure, testable `graphLayout.ts` module injected verbatim into the webview

### Fixed

- `parseStatus` no longer drops the second path of an updated-but-unmerged (`U`) entry
- Graph columns are parsed correctly even when a commit hash is padded by graph-drawing characters (e.g. `* |   a1b2c3…`)

## 0.3.5

### Changed

- Replaced the GitLoupe icon with a theme-independent blue and coral mark
- Added a new GitHub and Marketplace introduction banner
- Refined the English product description around visual history and safe local workflows

## 0.3.4

### Changed

- Refined the GitLoupe icon for clearer activity-bar and Marketplace display

## 0.3.3

### Changed

- Added GitHub Sponsors metadata and project funding configuration
- Refined GitHub and Marketplace documentation for English-speaking users

## 0.3.2

### Added

- Drag-to-reorder commits with guarded interactive rebase and recovery branches
- Read-only Launchpad discovery for public GitLab merge requests and Bitbucket Cloud pull requests

### Fixed

- Avoid no-op history rewrites and make graph drag handling reliable across webview drag events
- Follow validated GitLab pagination headers when loading merge requests

## 0.3.1

### Changed

- Refreshed the Marketplace icon with the Git graph magnifier mark

## 0.3.0

### Added

- Native Welcome, Home, and Inspect views in the GitLoupe activity-bar container
- Visual History selection synchronization between the timeline, revision list,
  and commit details
- Marketplace-specific product documentation and packaging support

### Changed

- Refreshed the GitHub README with a focused product overview and quick start
- Refined the GitLoupe icon for light and dark themes with a transparent PNG
  and theme-aware SVG activity-bar glyph

## 0.2.1

### Added

- Local/private-network Ollama support for commit messages and change explanations
- Pull, push, publish, merge, branch rebase, revert, reset, and undo actions
- Staged-only, unstaged-only, and combined working-file diffs
- Merge, rebase, cherry-pick, and revert conflict continuation controls
- Manual current, incoming, and delete conflict resolutions
- Multi-file stage, unstage, stash, discard, and multi-diff workflow
- Whole-file blame annotations and previous-revision comparison
- Branch-focused graph scope
- Launchpad pagination, transient-request retries, pinning, and snoozing
- Extension Host smoke tests, CI matrix, dependency audit, and Dependabot

### Security

- Restrict trusted blame hover commands to an explicit allowlist
- Escape untrusted author, email, and commit-message Markdown
- Reject Ollama endpoints outside loopback and private IP networks
- Store optional Ollama gateway credentials in VS Code SecretStorage

### Performance

- Cancel superseded full graph Git processes
- Watch active graph worktrees for live WIP refresh
- Skip offscreen graph row rendering with CSS content visibility

### Fixed

- Allow local Ollama model discovery before a model has been selected

## 0.2.0

- Added the Graph Workbench, Visual History, worktrees, stashes, blame, and
  the provider-neutral Pull Request Launchpad.

## 0.1.0

- Initial Marketplace release.
