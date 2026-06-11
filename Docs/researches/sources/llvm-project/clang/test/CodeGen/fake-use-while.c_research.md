# Research: sources/llvm-project/clang/test/CodeGen/fake-use-while.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fake-use-while.c`
Purpose: regression for emitting fake uses when a `while` body can return and leaves no insertion point afterward. `foo` is tiny; risk is assertion failure during cleanup/fake-use placement.
