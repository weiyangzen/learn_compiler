# Research: sources/llvm-project/clang/test/Modules/Inputs/cxx-irgen-left.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-irgen-left.h`
Includes `cxx-irgen-top.h`, creates global `S<int> s`, instantiates `min`, `CtorInit`, special-member cases, and operator-delete lookups. Role is left half of IRGen/import merge test. Risk/study: declaration vs definition instantiation boundaries.
