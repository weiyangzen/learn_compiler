# Research: sources/llvm-project/clang/test/SemaTemplate/member-initializers.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/member-initializers.cpp`
Minimal no-diagnostic test for constructor member-initializer ordering in class templates and derived templates. `A<T>() : j(10), i(10)` and `B<T>() : A<T>()` exercise templated constructors without any special diagnostics. Integration role is basic sanity coverage for templated member initializer lists.
