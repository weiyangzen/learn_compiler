# Research: sources/llvm-project/clang/test/Profile/cxx-structors.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-structors.cpp`
Purpose: checks which constructor/destructor variants get profile data in C++ object initialization at global scope and in `main`. Important symbols are `Foo`, `Bar`, `Baz`, `Quux`; base variants (`C2/D2`) should be instrumented, while complete variants (`C1/D1`) should not. Integration role: ABI-aware special-member profiling regression test. Study note: global object definitions force constructor emission without needing explicit calls.
