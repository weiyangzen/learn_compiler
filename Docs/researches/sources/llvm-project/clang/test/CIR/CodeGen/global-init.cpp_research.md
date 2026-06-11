# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-init.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-init.cpp`
- Purpose: broad regression suite for global initialization/destruction: ctor-only, dtor-only, ctor+dtor, complex-number init, FP-to-int init, and array destructor registration.
- Important symbols: `NeedsCtor`, `NeedsDtor`, `NeedsCtorDtor`, `ArrayDtor`, globals `needsCtor`, `needsDtor`, `needsCtorDtor`, `num`, `a`, `fp`, `i`, `arrDtor`.
- Dependencies/integration: shows CIR before/after LoweringPrepare, helper generation `__cxx_global_var_init*`, `__cxx_global_array_dtor`, `__cxa_atexit`, and aggregate `_GLOBAL__sub_I_*`.
- Risks/study notes: a central study file for CIR global-init lowering. Comments explicitly note differences from classic codegen around array-dtor helper shape and argument passing.
