# Research: sources/libbpf/.github/workflows/ondemand.yml

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/.github/workflows/ondemand.yml`
- Purpose: manual dispatch wrapper for parameterized vmtest runs.
- Key details: accepts `arch`, `llvm-version`, `kernel`, `pahole`, and `runs-on`; job name encodes kernel/LLVM/pahole selection.
- Dependencies/integration: delegates entirely to reusable workflow `vmtest.yml`, passing through the workflow-dispatch inputs.
- Risks/study notes: this file contains no build logic itself; correctness depends on `vmtest.yml` and on valid caller-provided strings.
