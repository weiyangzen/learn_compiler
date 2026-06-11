# Research: sources/llvm-project/clang/test/Profile/cxx-virtual-destructor-calls.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-virtual-destructor-calls.cpp`
Purpose: verifies only base destructor bodies, not complete or deleting destructor variants, get profile counters for a class with virtual destruction and member teardown. Important symbol is `B::~B`; `D2` has counters/data, `D1` and `D0` must not. Integration role: narrow ABI regression focused on virtual destructor call graph lowering. Study note: complements the broader deleting-dtor ABI test.
