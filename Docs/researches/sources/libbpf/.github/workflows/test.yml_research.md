# Research: sources/libbpf/.github/workflows/test.yml

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/.github/workflows/test.yml`
- Purpose: regular test workflow that reuses the vmtest pipeline.
- Key details: triggers on PRs, pushes, and daily cron; concurrency cancellation is separate from build workflow; current matrix has a single config: `ubuntu-24.04`, `x86_64`, LLVM 21, `pahole=master`.
- Dependencies/integration: thin wrapper around `vmtest.yml`; centralizes default CI selftest coverage.
- Risks/study notes: matrix is intentionally narrow in this snapshot, so broader arch/kernel coverage must come from `ondemand.yml` or manual expansion.
