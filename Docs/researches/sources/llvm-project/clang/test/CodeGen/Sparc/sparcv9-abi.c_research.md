# Research: sources/llvm-project/clang/test/CodeGen/Sparc/sparcv9-abi.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparcv9-abi.c`
Purpose: Broad SPARC V9 ABI regression suite covering integer extension, empty structs, aligned aggregates, varargs, and return conventions. Important symbols include `f_empty*`, `f_small`, `f_medium*`, `f_large*`, `f_tiny`, `call_tiny`, and `f_variable`; the checks focus on coercions, `sret`, `inreg`, padding placement, and `va_arg` pointer advancement/alignment. Integration role is foundational ABI coverage across many frontend lowering paths. Risk/study note: because it encodes many ABI rules in one file, it is valuable for study but harder to localize when a single check fails.
