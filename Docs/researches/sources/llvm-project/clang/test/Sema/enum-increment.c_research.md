# Research: sources/llvm-project/clang/test/Sema/enum-increment.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/enum-increment.c`
Positive test that increment/decrement and arithmetic on enum-typed lvalues are accepted in C. `A`/`test` are minimal; integration role is guarding against over-restrictive enum arithmetic checks. Study note: this is permissive C behavior, not scoped-enum C++ behavior.
