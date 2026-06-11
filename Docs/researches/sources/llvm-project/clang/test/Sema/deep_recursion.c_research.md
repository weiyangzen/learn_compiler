# Research: sources/llvm-project/clang/test/Sema/deep_recursion.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/deep_recursion.c`
Positive no-diagnostics stress test with one enormous comma expression inside `func`. There are no semantic features beyond expression parsing depth; the integration role is guarding against recursion/stack issues in Sema/AST construction for very long expression chains. Study note: the `-I %S/Inputs` is unused semantically here; the value is purely stress coverage.
