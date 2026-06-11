# Research: sources/llvm-project/clang/test/Profile/def-dtors.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/def-dtors.cpp`
Purpose: verifies a defaulted derived destructor is instrumented and represented in coverage mapping. Important symbol is `Derived::~Derived()` (`D2` body) and the expected five coverage-function records. Integration role: destructor counterpart to defaulted ctor/assignop tests. Study note: this test also proves destruction of a stack object in `main` is enough to require emitted body/counters.
