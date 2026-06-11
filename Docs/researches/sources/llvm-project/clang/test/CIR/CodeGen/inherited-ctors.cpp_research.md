# Research: sources/llvm-project/clang/test/CIR/CodeGen/inherited-ctors.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/inherited-ctors.cpp`
- Purpose: covers inherited constructors, variadic inherited constructor calls, virtual-base constructor forwarding, VTT/vptr setup, and delegating constructor argument emission.
- Important symbols: `Base`, `Derived`, `VirtDerived`, `VirtualDelegatingCtor`, plus `emitDelegateCallArgs`, `cannotEmitDelegateCallArgs`, `fallsthrough`.
- Dependencies/integration: exercises `cir.base_class_addr`, `cir.vtt.address_point`, `cir.vtable.address_point`, and constructor call ABI shapes.
- Risks/study notes: comments document a real CIR vs classic-codegen mismatch: OGCG passes an extra unused argument in one virtual ctor path. This file is highly ABI-sensitive and valuable for constructor lowering study.
