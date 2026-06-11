# Research: sources/llvm-project/clang/test/Modules/Inputs/libstdcxx-ambiguous-internal/d.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/libstdcxx-ambiguous-internal/d.h`
Includes `b.h` and `c.h`, defines inline `g()` calling `f()` and `h()` returning `n`. Role is exposing ambiguity if internal entities fail to merge.
