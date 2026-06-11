# Research: sources/llvm-project/clang/test/CodeGen/attr-noinline.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-noinline.c`
Purpose: minimal smoke test that `__attribute__((noinline))` survives IR emission, verified by grepping the produced `.ll`. The only symbol is `t1`; no `FileCheck` structure is used. Integration role is extremely simple regression coverage; risk is low but the test is coarse because it only checks textual presence.
