# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/multiple-inheritance.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/multiple-inheritance.cpp`
Purpose: checks relative vtable emission and dispatch for multiple inheritance. `C`’s vtable contains two sub-vtables, both pointing RTTI to `C`, with the secondary one carrying nonzero `offset_to_top` and a thunk `_ZThn8_N1C3barEv` for `B::bar` adjustment. Integration role is ABI coverage for secondary bases and thunked dispatch; risks are wrong secondary-base offsets, wrong thunk target, or incorrect `llvm.load.relative` offsets during calls.
