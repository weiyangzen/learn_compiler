# Research: sources/llvm-project/clang/test/CodeGen/attr-used.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-used.c`
Purpose: checks lowering of `used` on globals, static functions, local statics, and tentative globals, with Darwin using `@llvm.used` and non-Darwin using `@llvm.compiler.used`. Key symbols are `g0`, `f0`, `f1.l0`, and `a0`. Integration is linker-retention metadata; risk is target-specific list selection.
