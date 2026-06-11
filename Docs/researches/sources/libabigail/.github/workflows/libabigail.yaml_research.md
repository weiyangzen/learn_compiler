# Research: sources/libabigail/.github/workflows/libabigail.yaml

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/.github/workflows/libabigail.yaml`
- Purpose: PR-only ABI comparison pipeline that builds libabigail from the PR, captures shared libraries from the container image/environment, and compares them against “latest”.
- Important configuration: `get-latest` and `get-pr` both run inside `ghcr.io/woodard/libabigail-ubuntu-22.04:latest`; artifacts `latest-libs` and `pr-libs` feed the `abi` job matrix over four libraries.
- Dependencies: artifact upload/download actions, Spack environment at `/opt/abigail-env`, `buildsi/libabigail-action@0.0.11`.
- Integration role: automates `abidiff`-based ABI regression checks on libabigail itself and a few system libraries present in the same environment.
- Risks: commented-out release baseline means comparisons are only PR vs latest; `spack install` behavior depends on container contents; copied system libraries are host-image specific.
- Study notes: the final action uses `abidiff: previous/${lib} current/${lib}` and `abidw` as a supplemental dump, so artifact naming consistency matters.
