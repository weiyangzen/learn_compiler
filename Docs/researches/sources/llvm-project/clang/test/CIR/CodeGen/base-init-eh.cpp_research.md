# Research: sources/llvm-project/clang/test/CIR/CodeGen/base-init-eh.cpp

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/base-init-eh.cpp`
Purpose: tests C++ exception-cleanup generation for base-class construction, including virtual base initialization and vtable setup.

- Configuration: C++ exceptions enabled with `-fexceptions -fcxx-exceptions` on `x86_64-unknown-linux-gnu`.
- Important symbols: `Base`, `Derived`, `VirtDerived`, `mayThrow`, `test_base_initializer`, `test_virt_base_initializer`.
- Dependencies/integration: exercises CIR EH constructs (`cir.cleanup.scope`, `cleanup eh`), base-address computation (`cir.base_class_addr`), vtable materialization, and lowering to LLVM `invoke`, `landingpad`, cleanup calls, and `resume`.
- Key behaviors: after constructing `Base`, a throwing body must destroy the already-built base; virtual inheritance additionally stores the vptr before the potentially throwing call; OGCG and CIR differ in structure but should preserve the same cleanup semantics.
- Risks: EH CFG shape is notoriously fragile; virtual table address-point offsets are ABI-sensitive; OGCG block order is already acknowledged as different from CIR-to-LLVM.
- Study notes: the central invariant is “base subobject gets cleaned up if later constructor work throws.”
