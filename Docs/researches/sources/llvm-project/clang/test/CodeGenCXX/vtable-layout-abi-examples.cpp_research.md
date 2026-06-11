# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-layout-abi-examples.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-layout-abi-examples.cpp`
Purpose: compare Clang’s dumped vtable layouts against published Itanium C++ ABI examples. Important symbols are the `Test1`/`Test2`/`Test3` class hierarchies, `-fdump-vtable-layouts`, and checks for entry-by-entry `offset_to_top`, `vbase_offset`, `vcall_offset`, RTTI, and thunk adjustments. Dependencies are Clang’s vtable dumper, not LLVM IR shape. Study note: this is a high-value reference file for understanding Clang’s internal vtable model because the expected text mirrors ABI documentation closely.
