# Research: sources/llvm-project/clang/test/CodeGenCXX/type-aware-placement-operators.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-aware-placement-operators.cpp`
Exercises typed placement `new`/matching `delete` with extra `Context&`, free vs member forms, and explicit alignment arguments. The key risk is exceptional cleanup selecting the wrong matching delete signature after construction failure, especially when both contextful and contextless typed deletes exist.
