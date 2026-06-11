# Research: sources/llvm-project/clang/test/CodeGenCXX/type-cache.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-cache.cpp`
Minimal MSVC type-cache regression for a function returning struct `z` by value and then being called from `g()`. The value is purely “emit the correct call, don’t confuse the cached function type.”
