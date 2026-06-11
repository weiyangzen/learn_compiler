# Research: sources/llvm-project/clang/test/CodeGenCXX/zos-mangle-ptr-size-address-space.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/zos-mangle-ptr-size-address-space.cpp`
Purpose: verify z/OS-specific mangling and IR typing for `__ptr32` pointers, including return types and pointer-to-pointer cases. Important symbols are `f1`-`f4`, especially `ptr addrspace(1)` in signatures. Dependencies are z/OS extensions, address-space-aware pointer typing, and mangling. Study note: the test shows `__ptr32` affects both IR pointee address space and mangled type spelling.
