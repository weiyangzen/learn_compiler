# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-depth.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth.cpp`
Dual-mode regression for template-depth overflow in either class inheritance or exception specs, depending on `NOEXCEPT`. Important symbols are `X<T> : X<T*>` and `S() noexcept(noexcept(S<S>()))`; dependencies are multiple `RUN` lines, one via driver flag spelling `-ftemplate-depth-5`. Study note: this also covers driver/frontend option plumbing, not just Sema.
