# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-default.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-default.cpp`
Regression for default template-depth overflow via infinitely-recursive inheritance `X<N,T> : X<N+1,T*>`. Dependencies include `-ftemplate-backtrace-limit=2`, unsupported ASan/NetBSD/Windows-gnu annotations, and optional UBSan warning suppression. Study note: purpose is less semantic correctness than ensuring graceful failure without stack blowup.
