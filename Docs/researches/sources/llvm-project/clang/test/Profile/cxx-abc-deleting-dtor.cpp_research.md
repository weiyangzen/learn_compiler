# Research: sources/llvm-project/clang/test/Profile/cxx-abc-deleting-dtor.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-abc-deleting-dtor.cpp`
Purpose: ensures deleting destructor variants are not separately instrumented in either MSVC or Itanium C++ ABI. Important symbols are ABI-mangled destructor variants (`D0/D1/D2`, `??_G`, `??1`) and absence of `__profn_`/counter emission on deleting forms while base destructors still increment profiles. Integration role: protects special-member ABI lowering from double-counting and spurious profile symbols. Study note: the pure-virtual base deleting dtors intentionally trap without instrumentation.
