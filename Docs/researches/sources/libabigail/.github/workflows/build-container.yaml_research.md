# Research: sources/libabigail/.github/workflows/build-container.yaml

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/.github/workflows/build-container.yaml`
- Purpose: GitHub Actions workflow that builds and optionally publishes three container images used by libabigail CI/dev environments.
- Important configuration: triggers on nightly cron, manual dispatch, `develop` pushes, PRs, and releases; matrix entries pair Dockerfile, GHCR URI, and whether that image also updates `ghcr.io/woodard/libabigail:latest`.
- Dependencies: `actions/checkout@v3`, `docker/login-action@v1`, Docker daemon on `ubuntu-latest`, repository `docker/` Dockerfiles, GHCR `GITHUB_TOKEN`.
- Integration role: produces the base/test containers referenced by other workflows, especially Ubuntu and Fedora ABI-check environments.
- Risks: cache strategy is only `docker pull :latest`; “make space” step deletes preinstalled toolchains; manual-dispatch input is a workaround placeholder; release tagging assumes the `latest` tag was already built correctly.
- Study notes: the `Set Environment` step converts matrix indexes into named env vars so later shell steps stay readable.
