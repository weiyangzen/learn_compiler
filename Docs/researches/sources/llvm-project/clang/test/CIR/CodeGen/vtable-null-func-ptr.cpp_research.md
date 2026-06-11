# Research: sources/llvm-project/clang/test/CIR/CodeGen/vtable-null-func-ptr.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vtable-null-func-ptr.cpp`
Purpose: checks CIR vtable constant emission for Itanium ABI cases where a vtable slot holds a null function pointer, including construction vtables.

Important symbols/configuration: diamond-like hierarchy `A`, `B : virtual A`, `C : virtual A`, `D : B, C`; `D::d()`. The file uses `-mmlir -mlir-print-ir-before=cir-cxxabi-lowering` and checks `_ZTV1D`, `_ZTC1D0_1B`, and `_ZTC1D16_1C` before and after lowering. Visible constant contents include null pointers, RTTI globals, thunk offsets encoded as integer-to-pointer constants, and `A::f` / `D::d` function pointers.

Dependencies/integration role: this is a specialized ABI-layout test for vtable and construction-vtable constants in complex inheritance. It ensures CIR can represent null function slots and non-function pointer entries in a single vtable object.

Risks: extremely layout-sensitive. Offsets like `-16` and `16`, sub-vtable partitioning, and null-slot placement are all ABI-canonical details; any inheritance-layout or constant-emission refactor will affect it.

Study notes: the “before=cir-cxxabi-lowering” run line matters because the test is partly about preserving these constants through the lowering pipeline, not just final LLVM IR equivalence.
