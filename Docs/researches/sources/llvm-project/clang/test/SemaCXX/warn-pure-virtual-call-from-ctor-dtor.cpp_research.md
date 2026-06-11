# Research: sources/llvm-project/clang/test/SemaCXX/warn-pure-virtual-call-from-ctor-dtor.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-pure-virtual-call-from-ctor-dtor.cpp`
Purpose: checks warnings for direct pure-virtual dispatch from constructors/destructors, where dynamic overrides are unavailable. Important coverage includes pointer calls that should not warn, fully qualified calls that should not warn here, and template instantiations (`TA<float>`, `TA<long>`) with instantiation notes; integration is constructor/destructor context awareness in virtual-call analysis.
