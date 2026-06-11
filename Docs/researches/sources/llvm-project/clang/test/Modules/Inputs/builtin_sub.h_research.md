# Research: sources/llvm-project/clang/test/Modules/Inputs/builtin_sub.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/builtin_sub.h`
Defines `getBos1` using `__builtin_object_size(p, 0)` and macro `IS_CONST`. Role is builtin propagation to submodules. Risk/study: depends on `p` from `builtin.h`.
