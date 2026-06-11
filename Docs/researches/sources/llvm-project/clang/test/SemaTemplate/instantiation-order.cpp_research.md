# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-order.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-order.cpp`
Tests ordering of substitutions between return type SFINAE and parameter-type hard errors. `f<int>(0)` should SFINAE away because failure is in return type, while `g<int>(0)` hard-errors because `A<int>::X` substitution occurs in a parameter type. Integration role is precise conformance coverage for when substitution failure is soft vs hard.
