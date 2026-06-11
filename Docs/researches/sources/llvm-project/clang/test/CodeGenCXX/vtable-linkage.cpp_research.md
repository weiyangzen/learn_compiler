# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-linkage.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-linkage.cpp`
Purpose: non-address-space twin of the previous linkage suite. Important symbols and cases are the same: anonymous namespace `A`, key-function `B`/`D`, template families `E`/`F`, `G<int>`, `H<int>`, and `I<int>` with VTT needs. Dependencies are Itanium ABI linkage and optimization-driven `available_externally` emission. Study note: compare against the address-space version to separate linkage policy from target pointer-space details.
