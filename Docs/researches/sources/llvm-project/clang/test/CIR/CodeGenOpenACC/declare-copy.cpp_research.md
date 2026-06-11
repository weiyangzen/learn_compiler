# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-copy.cpp

Source group: `group-005081-a5c6a77d689e`
Grouped report: `Docs/researches/groups/group-005081-a5c6a77d689e_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-copy.cpp`
- Purpose: tests `#pragma acc declare copy(...)` in C++ for member functions, out-of-line definitions, free functions, locals, parameters, pointers, and array sections, with cleanup-scope correctness.
- Important symbols/configuration: `HasSideEffects`, `Struct::MemFunc1`, `Struct::MemFunc2`, `NormalFunc`, `do_thing`, and array-section bounds built with `acc.bounds lowerbound/extents/stride/startIdx`.
- Lowering model: `declare copy` enters with `acc.copyin` plus `acc.declare_enter`, and exits with `acc.declare_exit token(...)` followed by `acc.copyout`; checks both plain and modified forms (`always`, `alwaysin`, `alwaysout`, `capture`).
- C++ integration role: verifies generated CIR respects object lifetime and scoping by nesting `cir.cleanup.scope` around `declare` regions, including stacked declarations and declarations inside inner compound scopes; constructors for `HasSideEffects` and array construction loops must appear before declaration lowering.
- Array/pointer handling: pointer sections like `ArgHSEPtr[1:1]` and arrays like `LocalHSEArr[1:1]` require explicit bounds objects and use different pointer element types in `varPtr`/`copyout`.
- Risks/study notes: this file is especially sensitive to cleanup placement; the core regression is not just clause lowering but ensuring the generated exit/copyout sequence is attached to the right lexical scope and survives nested blocks and later calls.
