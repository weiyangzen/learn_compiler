# Research: sources/llvm-project/clang/test/Modules/Inputs/DebugInfoNamespace/B.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/DebugInfoNamespace/B.h`
Declares `namespace N { struct B {}; }`; counterpart to `A.h` for cross-module namespace debug info. Risk/study: ownership of `N` in debug metadata is what matters.
