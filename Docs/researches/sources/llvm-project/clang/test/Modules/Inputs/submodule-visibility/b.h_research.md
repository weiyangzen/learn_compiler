# Research: sources/llvm-project/clang/test/Modules/Inputs/submodule-visibility/b.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-visibility/b.h`
Defines `int m = n`, includes `other.h` and `c.h`, warns if `A` leaked, defines `B`, and template `b_template` referencing `N::C::f`. Role is visibility/leakage consumer.
