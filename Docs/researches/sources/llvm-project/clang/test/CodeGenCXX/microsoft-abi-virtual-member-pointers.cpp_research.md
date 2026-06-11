# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-virtual-member-pointers.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-virtual-member-pointers.cpp`
Purpose: tests thunks synthesized for virtual member-function pointers under the MS ABI, including different slot indices, calling conventions, variadics, struct return, inalloca parameters, and internal linkage. Important symbols are member-pointer assignments in `f()`, the generated `??_9...` thunk symbols, and the `musttail` forwarding bodies that load from the vftable and tail-dispatch with `...`. Integration role: specifies how a member-function pointer to a virtual method becomes an ABI thunk rather than raw code address; risk is mostly prototype/calling-convention mismatches and thunk reuse, and study should compare slot numbering between 32-bit and 64-bit manglings.
