# Research: sources/llvm-project/clang/test/CodeGen/Sparc/sparc-arguments.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparc-arguments.c`
Purpose: Confirms byval alignment propagation in SPARC calls when C-level alignment exceeds what LLVM IR type layout alone would imply. Important symbols are `struct s1` with `aligned(8)`, global `x1`, and call/declaration of `f1_helper`. Integration role is ABI correctness at the Clang-to-LLVM boundary, especially for byval arguments. Risk/study note: this is a narrow alignment regression test and does not cover multiple arguments or return paths.
