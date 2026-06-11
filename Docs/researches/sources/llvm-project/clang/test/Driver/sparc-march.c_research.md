# Research: sources/llvm-project/clang/test/Driver/sparc-march.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sparc-march.c`
Purpose: ensures `-march=` is rejected on SPARC targets. This protects the current driver contract that SPARC uses `-mcpu`/`-mtune` rather than `-march`, and the visible behavior is a diagnostic only. Risk: if future support is added, this test must flip.
