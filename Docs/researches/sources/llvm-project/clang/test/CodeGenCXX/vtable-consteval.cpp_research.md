# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-consteval.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-consteval.cpp`
Purpose: same semantic test as the address-space variant, but compares Itanium (`x86_64-linux`) and MS ABI (`x86_64-windows`). Important symbols are `A`-`F`, global instances, Itanium `_ZTV*` vs MSVC `??_7*`/`??_R4*` artifacts, and alias emission for MS ABI vfptr globals. Dependencies are Clang’s dual ABI codegen paths and C++20 virtual `consteval` handling. Study note: useful for seeing that `consteval` slots disappear under both ABIs, but the resulting table shapes and symbol families differ materially.
