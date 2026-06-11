# Research: sources/libbpf/.github/workflows/build.yml

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/.github/workflows/build.yml`
- Purpose: primary build CI workflow for libbpf across Debian variants and Ubuntu architectures.
- Key details: triggers on PRs, pushes, and daily cron; uses concurrency cancellation; Debian job fans out across compiler/sanitizer targets, while Ubuntu job tests `aarch64`, `ppc64le`, `s390x`, and `amd64`.
- Dependencies/integration: reuses local composite actions for setup and Debian builds; cross-arch Ubuntu builds depend on QEMU and `ci/build-in-docker.sh`, while native `amd64` uses `ci/managers/ubuntu.sh`.
- Risks/study notes: non-amd64 jobs run in Docker with mounted workspace and copied `ci_setup`, so path assumptions matter; build coverage is compile/link focused, not runtime functional testing.
