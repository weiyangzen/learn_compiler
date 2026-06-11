# Research: sources/llvm-project/clang/test/CodeGen/forceinline.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/forceinline.c`
Purpose: checks MSVC `__forceinline` causes elimination of the call to `foo` while preserving the underlying `bar` call. `i_want_bar` is the real probe; integration role is frontend inlining attribute emission.
