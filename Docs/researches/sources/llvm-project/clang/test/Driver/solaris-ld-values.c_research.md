# Research: sources/llvm-project/clang/test/Driver/solaris-ld-values.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/solaris-ld-values.c`
Purpose: checks selection of Solaris `values-*.o` startup objects for C modes and dialects. Important configs are `-ansi`, `-std=c89/c90/c11/gnu89/gnu11`, with expected `values-Xc.o` vs `values-Xa.o` and `values-xpg4.o` vs `values-xpg6.o`; integration role is ABI/runtime startup compatibility for language modes. Risk: obscure but important startup-object mapping logic is easy to break during driver cleanup.
