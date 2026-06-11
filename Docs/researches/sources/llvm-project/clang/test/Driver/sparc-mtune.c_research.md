# Research: sources/llvm-project/clang/test/Driver/sparc-mtune.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sparc-mtune.c`
Purpose: SPARC counterpart for tuning-only CPU selection. It verifies `-mtune` becomes `-tune-cpu` while preserving the chosen triple, keeping optimization-tuning separate from ISA selection. Risk: low, but it protects a common “tune vs target” separation invariant.
