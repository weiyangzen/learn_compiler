# Research: sources/llvm-project/clang/test/CIR/CodeGen/virtual-function-calls.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/virtual-function-calls.cpp`
Purpose: baseline CIR coverage for vtable emission, constructor vptr initialization, direct virtual dispatch, and cleanup-scoped virtual calls without EH.

Important symbols/configuration: `struct A` with constructor and virtual `f(char)`, `struct B` with destructor and virtual `f(char)`, functions `f1` and `call_virtual_fn_in_cleanup_scope`. The constructor test checks `cir.vtable.address_point` and `cir.vtable.get_vptr`; virtual call tests check `cir.vtable.get_virtual_fn_addr` followed by indirect `cir.call`.

Dependencies/integration role: this is a core CIR C++ ABI smoke test for object model lowering. It bridges record metadata (`!cir.vptr`), private vtable globals, constructor initialization, and indirect call sequence generation.

Risks: address-point math is ABI-sensitive; the notes already call out that CIR and OGCG use equivalent but structurally different GEPs. If vtable layout, `inrange` GEP formation, or cleanup-scope lowering changes, this test will move quickly.

Study notes: `A::A()` is empty in source solely to force constructor emission and make the vptr store observable. `f1` is the cleanest minimal example of CIR virtual dispatch mechanics.
