# Research: sources/llvm-project/clang/test/CodeGen/attr-leaf.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-leaf.c`
Purpose: checks that `__attribute__((leaf))` lowers to the LLVM `nocallback` attribute. The only symbol is `f`, compiled at `-Oz` to ensure normal optimization context. Integration role is a minimal regression test for attribute mapping; risk is small but tied to LLVM attribute spelling changes.
