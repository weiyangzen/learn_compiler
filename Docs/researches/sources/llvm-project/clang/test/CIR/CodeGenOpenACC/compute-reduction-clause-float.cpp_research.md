# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-float.cpp

Source group: `group-005078-60a7c0fa0d99`
Grouped report: `Docs/researches/groups/group-005078-60a7c0fa0d99_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-float.cpp`
Purpose: CIR codegen regression test for OpenACC `reduction` clauses on `float`, fixed-size `float[5]`, and bounded array-section forms inside a templated `acc_compute<T>()`, instantiated as `float`. It validates that Clang lowers each reduction kind to the expected `acc.reduction.recipe` with correct init and combiner regions.

Important symbols/configuration:
- `// RUN:` uses `clang_cc1` with `-fopenacc -emit-cir -fclangir` and checks emitted CIR via `FileCheck`.
- `acc_compute<T>()` declares `T someVar;` and `T someVarArr[5];` then emits many `#pragma acc parallel reduction(...)` cases.
- Tested operators for scalar and array forms: `+`, `*`, `max`, `min`, `&&`, `||`.
- Array-section coverage includes whole-array reduction (`someVarArr`), single-bound form (`someVarArr[2]`), and parsing-only smoke coverage for slice form (`someVarArr[1:1]`), though the latter has no explicit `CHECK` bodies here.

Dependencies/integration role:
- Depends on CIR/OpenACC dialect ops such as `acc.reduction.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`, `acc.yield`, plus CIR ops like `cir.alloca`, `cir.const`, `cir.for`, `cir.ptr_stride`, `cir.cast`, `cir.ternary`, `cir.cmp`, and float/bool casts.
- Exercises the contract between OpenACC semantic lowering and CIR recipe generation, especially identity-value selection and elementwise array combination.
- Bounded array-section recipes show integration with `!acc.data_bounds_ty`, proving bounds are threaded into init/combiner regions rather than hardcoded.

Risks and edge cases covered:
- Identity constants must match operator semantics: `0` for add/lor, `1` for mul/land, `-FLT_MAX` for max, `FLT_MAX` for min.
- Logical reductions on `float` require explicit `float_to_bool` and `bool_to_float`; this test would catch regressions that incorrectly use numeric ops.
- Array reductions must lower to loops over the correct extent, with pointer decay and `cir.ptr_stride`; off-by-one or bound-type issues are specifically exercised in the sectioned forms.
- `max`/`min` combine via `cir.cmp lt` plus `cir.ternary`; NaN behavior is not explored here, so this is structural rather than semantic IEEE validation.

Study notes:
- Recipe symbol names encode operator/type/shape, e.g. `@reduction_add__ZTSf`, `@reduction_add__ZTSA5_f`, and bounded variants like `__Bcnt1__`.
- Whole-array init sometimes uses bulk constants (`#cir.zero`, `#cir.const_array`) while sectioned array init emits an explicit bounds-driven loop.
- The final `// CHECK-NEXT: cir.func ... @_Z11acc_compute` acts as a fence to ensure all expected recipes were emitted before the function body.
