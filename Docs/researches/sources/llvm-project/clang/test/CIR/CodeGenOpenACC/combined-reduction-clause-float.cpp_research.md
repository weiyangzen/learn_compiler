# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-float.cpp

Source group: `group-005072-77f748ffa4f8`
Grouped report: `Docs/researches/groups/group-005072-77f748ffa4f8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-float.cpp`

Purpose: CIR codegen test for OpenACC `parallel loop reduction(...)` on `float`, `float[5]`, and bounded array-section forms. It verifies that Clang lowers combined reductions into `acc.reduction.recipe` regions with the right identity initialization, combiner logic, and bound-aware loops.

Important symbols/configuration:
- `// RUN:` drives `clang_cc1` with `-fopenacc -emit-cir -fclangir`, then checks emitted CIR with `FileCheck`.
- `template<typename T> void acc_combined()` is instantiated via `uses()` as `acc_combined<float>()`.
- Coverage includes scalar `someVar`, whole-array `someVarArr`, element-count form `someVarArr[2]`, and compile-only smoke cases for slice syntax `someVarArr[1:1]`.
- Checked recipe names encode type/shape, e.g. `@reduction_add__ZTSf`, `@reduction_add__ZTSA5_f`, and bounded variants with `__Bcnt1__`.

Dependencies:
- OpenACC frontend semantics for `reduction`.
- CIR/ACC dialect ops such as `acc.reduction.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`, `cir.for`, `cir.ptr_stride`, `cir.ternary`, and scalar/array constants.
- `FileCheck` string matching; this file is tightly coupled to exact CIR spelling.

Integration role:
- Acts as a regression test for lowering built-in floating-point reductions in CIR.
- Demonstrates three lowering modes:
  - Scalar reductions: direct load/op/store.
  - Full-array reductions: generated elementwise loops over fixed extent `5`.
  - Bounded array-section reductions: loops parameterized by `!acc.data_bounds_ty`.

Risks:
- Highly brittle to CIR formatting/naming changes, especially exact recipe names, member op ordering, and constants like `3.4E+38`.
- Logical reductions on `float` depend on explicit `float_to_bool` and `bool_to_float` casts; any semantic change there will break expectations.
- `max`/`min` use hardcoded extreme constants rather than named abstractions, so target/type formatting differences could churn this test.
- The trailing `[1:1]` cases are not semantically checked; they only confirm the compiler still emits the function.

Study notes:
- Identity elements are operator-specific: `0` for `+`/`||`, `1` for `*`/`&&`, `-FLT_MAX` for `max`, `FLT_MAX` for `min`.
- Whole-array initialization uses either `#cir.zero` or explicit `#cir.const_array` identities, while scalar reductions use single-value stores.
- `max`/`min` combiners are modeled as `cir.cmp lt` plus `cir.ternary`, not dedicated max/min ops.
- Bounded recipes introduce an extra `!acc.data_bounds_ty` argument and wrap init/combiner work in `cir.scope`, which is the key lowering difference from whole-array recipes.
