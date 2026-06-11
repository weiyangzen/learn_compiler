# Research: sources/llvm-project/clang/test/SemaTemplate/missing-class-keyword-crash.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/missing-class-keyword-crash.cpp`
Small recovery test for a malformed template parameter list missing `class`/`typename`. `template <Foo> class Bar {}` should produce unknown-type and non-type-template-parameter diagnostics without crashing, then `Bar<G>` should be interpreted consistently. Integration role is parser recovery robustness.
