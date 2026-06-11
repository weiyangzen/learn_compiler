# Research: sources/llvm-project/clang/test/SemaTemplate/member-inclass-init-value-dependent.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/member-inclass-init-value-dependent.cpp`
Simple codegen-oriented regression for in-class member initializers that are value-dependent. `foo<Flags>::value = Flags && 0` and `T<int>::s = 0` are instantiated under `-emit-llvm-only`, so the goal is “accept and lower” rather than diagnostics. Study note: this is useful when tracking whether value-dependent initializers are instantiated too early or mishandled in IR generation.
