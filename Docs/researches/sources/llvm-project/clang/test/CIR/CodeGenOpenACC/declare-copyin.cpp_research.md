# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-copyin.cpp

Source group: `group-005081-a5c6a77d689e`
Grouped report: `Docs/researches/groups/group-005081-a5c6a77d689e_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-copyin.cpp`
- Purpose: validates `#pragma acc declare copyin(...)` for globals, namespace/anonymous-namespace globals, static data members, member functions, and free functions in C++.
- Important symbols/configuration: global/namespace/static objects `GlobalHSE1`, `NSHSE1`, `AnonNSHSE1`, `Struct::StaticMemHSE1`, companion ints and `[5]` arrays, plus function-level tests in `MemFunc1`, `MemFunc2`, and `NormalFunc`.
- Global integration role: top-level `declare copyin` must synthesize `acc.global_ctor` and `acc.global_dtor`; ctor path uses `cir.get_global` + `acc.copyin` + `acc.declare_enter`, while dtor path re-finds the device allocation with `acc.getdeviceptr`, then emits `acc.declare_exit` and `acc.delete`.
- Function/local integration: in local scopes, `declare copyin` lowers to `acc.copyin` + `acc.declare_enter`, then cleanup emits `acc.declare_exit token(...)` and `acc.delete`; no `copyout` is expected because this is copy-in-only behavior.
- Modifier and bounds coverage: tests unmodified, `always`, and `alwaysin` forms, and array-section lowering through explicit `acc.bounds` objects for `[1:1]`.
- Risks/study notes: name matching is intentionally broad for mangled namespace/static-member symbols, so this file mainly guards structural correctness of ctor/dtor synthesis and cleanup nesting rather than exact symbol spelling.
