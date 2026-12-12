# DSH Board

Early development preview. See [the plugin README](plugin/README.md) for scope, requirements, development commands and security limitations.

## Release

The plugin ships as a dsh plugin release, outside any core build (harness-control#2443 S6b). `plugin/package.json`
declares `engines.dsh`, which the release installer requires, and `plugin/cordis.patch.yml` mounts its own row.
To release: bump `plugin/package.json` (and `package-lock.json`) to an unreleased version, merge, then push the tag
`v<version>`. `.github/workflows/release.yml` (only for a tag on a commit `main` contains; the write token exists only in its `publish` job, which runs no repository code) checks, tests and packs it twice (same sha256 required), and attaches
the tarball and its `.sha256` to the GitHub release. Installing it on a box is harness-control's
`deploy/install-dsh-plugin-release.sh` (its `deploy/dsh-plugin-delivery.md` §8).
