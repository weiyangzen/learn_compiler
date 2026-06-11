# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/align-systemz-02.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/align-systemz-02.c`
Purpose: Tests ABI-dependent vector alignment/layout differences on SystemZ with and without the vector feature. Important symbols are `vec_sint`, globals `GlobVsi`/`GlobS`, and `fun()`, with checks for both IR layout and emitted assembly alignment/load-store strategy. Integration role is to prove that enabling vectors changes struct padding, global alignment, and codegen path. Risk/study note: this is a strong ABI/layout regression guard because both IR and asm expectations are pinned.
