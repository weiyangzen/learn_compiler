# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-virtual-inheritance.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-virtual-inheritance.cpp`
Purpose: large MS ABI regression suite for virtual inheritance vftables, thunks, return adjustments, destructor slots, and mangled symbol names under `-fms-extensions -fno-rtti -fdump-vtable-layouts`. Important symbols are the inheritance lattices around `A/B/C/D`, the `vdtors` and `return_adjustment` namespaces, and many `MANGLING-DAG`/`CHECK-LABEL` assertions that pin exact vfptr placement, vbtable indices, thunk `this` adjustments, and special deleting-destructor entries. Dependencies/integration: tied to Win32/i386 Microsoft ABI lowering and LLVM IR emission; it acts as broad regression coverage for prior PRs noted inline. Risks/study notes: extremely brittle to intentional ABI/mangling changes; study by grouping cases into plain override, diamond/vbase reorder, deleting-dtor, and covariant-return-adjustment scenarios.
