# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-virtual-inheritance.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-virtual-inheritance.cpp`
Purpose: broad behavioral test for virtual inheritance codegen: ctor/dtor prologues, vfptr/vbptr/vtordisp setup, virtual-call-site adjustment, deleting through vbase pointers, and several prior bug regressions. Important symbols are `VBase/B/C` plus namespaces `multiple_vbases`, `diamond`, `test2`, `test3`, `test4`, `test5`, `pr27621`, `issue_60465`, and the checked `??_D*` complete destructors. Integration role: this file connects layout metadata, ctor/dtor emission, and call lowering for virtual-inheritance objects; risk is wide because both caller and callee adjustments are covered, and study should separate “object construction state” checks from “ordinary call/delete” checks.
