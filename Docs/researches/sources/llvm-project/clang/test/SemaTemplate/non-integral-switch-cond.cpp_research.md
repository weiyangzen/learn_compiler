# Research: sources/llvm-project/clang/test/SemaTemplate/non-integral-switch-cond.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/non-integral-switch-cond.cpp`
Single-purpose negative test: instantiating `foo<T>::run` where `switch (Bad)` uses a non-integral member type. Integration role is ensuring template instantiation still enforces basic statement semantic rules and points at the instantiated switch condition.
