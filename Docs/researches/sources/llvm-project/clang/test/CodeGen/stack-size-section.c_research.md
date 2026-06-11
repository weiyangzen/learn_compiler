# Research: sources/llvm-project/clang/test/CodeGen/stack-size-section.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stack-size-section.c`
Purpose: assembly-level regression for `-fstack-size-section`. `foo` is trivial, but the emitted assembly should contain `.stack_sizes` only when the flag is present. Risk is section emission being lost in backend plumbing.
