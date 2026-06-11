# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-no-thunks.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-multiple-nonvirtual-inheritance-no-thunks.cpp`
Purpose: uses `-fdump-vtable-layouts` plus IR checks to prove many multiple-nonvirtual-inheritance layouts do not require thunks. Important symbols are the `test1`–`test9` hierarchies and the printed VFTable/VFTable-indices dumps, with light mangling checks for emitted `??_7...` globals. Integration role: documents the boundary where overriding across repeated bases still stays within plain direct entries or caller-side adjustment; risk is accidental over-generation of thunks or wrong table partitioning, and study should compare the left-only override, right-only override, “new virtual only”, and repeated-subobject cases.
