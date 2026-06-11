# Research: sources/libbpf/.github/workflows/cifuzz.yml

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/.github/workflows/cifuzz.yml`
- Purpose: OSS-Fuzz continuous fuzzing workflow for the upstream `libbpf/libbpf` repository.
- Key details: only runs on `master` pushes/PRs and only if `github.repository == 'libbpf/libbpf'`; matrix over `address`, `undefined`, and `memory` sanitizers; fuzz duration is 300 seconds.
- Dependencies/integration: delegates build and execution to `google/oss-fuzz/infra/cifuzz` actions; uploads `./out/artifacts` on crash when build succeeded.
- Risks/study notes: tracks `@master` of OSS-Fuzz actions instead of a pinned revision; only upstream repo gets coverage, so forks do not exercise this path.
