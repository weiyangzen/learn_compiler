# Research: sources/llvm-project/clang/test/Profile/def-ctors.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/def-ctors.cpp`
Purpose: tests instrumentation and coverage mapping for defaulted and copy constructors in a derived class. Important symbols are `Derived::Derived()` and `Derived::Derived(const Derived&)`, with counter increments and five coverage function records total. Integration role: special-member coverage/profiling regression. Study note: global `Derived dd;` forces some constructor emission independent of `main`.
