# Research: sources/llvm-project/clang/test/PCH/uses-seh.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/uses-seh.cpp`
Purpose: ensures Microsoft SEH constructs work when the code defining them lives in a PCH. The inline `f()` contains `__try` / `__except(shouldCatch())`, initializes global `x = f()`, and `FileCheck` verifies both the function and filter helper are emitted. Risk is SEH AST/codegen nodes not round-tripping through PCH.
