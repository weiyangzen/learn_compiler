# Research: sources/llvm-project/clang/test/Driver/cc1-spawnprocess.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cc1-spawnprocess.c`
- Purpose: defines when integrated cc1 runs in-process.
- Key coverage: `-fintegrated-cc1` vs `-fno-integrated-cc1`, `clang_cl` parity, `CCC_OVERRIDE_OPTIONS`, single-job vs multi-job heuristics, and cc1as support.
- Dependencies/integration: checks for the `(in-process)` marker in `-###` output.
- Risks/study notes: this locks policy, not just mechanics; job-count changes can flip these expectations.
