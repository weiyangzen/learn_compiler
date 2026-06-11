# Research: sources/llvm-project/clang/test/CIR/CodeGen/vbase.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vbase.cpp`
Purpose: tests CIR record layout and codegen for classes with virtual bases, including virtual dispatch, direct base calls, constructor vptr setup, and emitted vtable data.

Important symbols/configuration: `Base`, `Derived`, `DerivedFinal`, `A`, `B`, functions `f`, `g`, `ppp`, and constructor `_ZN1BC1Ev`. Key CIR ops include `cir.vtable.get_vptr`, `cir.vtable.address_point`, `cir.base_class_addr`, `cir.ptr_stride`, and explicit loads from vtable-adjustment slots.

Dependencies/integration: tied to Itanium C++ ABI concepts: vptr layout, address points, `_ZTV1B`, `_ZTI1B`, and constructor-side vtable installation. LLVM/OGCG comparisons show the same pointer arithmetic and vtable-address-point placement; the comment notes OGCG speculatively emits VTT/vtables not yet implemented in CIR.

Risks/study notes: this is ABI-heavy. The non-final `Derived` call path must compute the virtual base adjustment from the vtable, while `DerivedFinal` can use a direct base-class address. `B`’s constructor is the clearest low-level example of virtual-base-related vptr initialization.
