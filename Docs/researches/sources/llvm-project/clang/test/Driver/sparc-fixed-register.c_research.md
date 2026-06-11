# Research: sources/llvm-project/clang/test/Driver/sparc-fixed-register.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sparc-fixed-register.c`
Purpose: exhaustive check that `-ffixed-*` on SPARC reserves the expected G/O/L/I registers. The important emitted symbols are `+reserve-g1`, `+reserve-o2`, etc.; integration role is preserving ABI-affecting register reservation flags across many independent and combined cases. Risk: repetitive but valuable because any missing mapping silently changes register allocation.
