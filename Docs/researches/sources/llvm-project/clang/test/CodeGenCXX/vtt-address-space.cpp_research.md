# Research: sources/llvm-project/clang/test/CodeGenCXX/vtt-address-space.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtt-address-space.cpp`
Purpose: check that constructors for classes with virtual bases receive and forward VTT pointers in address-space-aware IR. Important symbols are the Itanium ABI sample hierarchy in `Test`, global `D d`, and checks for calls/definitions of `V2C2`, `C1C2`, and `C2C2` with `ptr addrspace(1) %vtt`. Dependencies are VTT generation, constructor splitting, and nonzero default object pointer spaces. Study note: unlike vtable tests, this one is about constructor parameter plumbing for virtual-base setup.
