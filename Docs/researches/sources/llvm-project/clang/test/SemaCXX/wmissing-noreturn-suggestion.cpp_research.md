# Research: sources/llvm-project/clang/test/SemaCXX/wmissing-noreturn-suggestion.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/wmissing-noreturn-suggestion.cpp`
Suggestion test for `-Wmissing-noreturn` on functions/lambdas/methods that always throw. It intentionally differs by standard level for lambda attributes (C++23 vs extension), and it checks that callers like `ensureZero` are not then misdiagnosed for missing returns. Final/override contexts in `GH167247` are part of the integration boundary.
