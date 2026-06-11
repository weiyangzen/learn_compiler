# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-default-ops.cpp

Source group: `group-005083-57b18810aa32`
Grouped report: `Docs/researches/groups/group-005083-57b18810aa32_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-default-ops.cpp`
- Purpose: regression test for Clang CIR OpenACC lowering of `#pragma acc loop reduction(...)` when the reduced object is a user-defined record, an array of records, or a bounded array section. It validates both recipe initialization and combiner generation.
- Configuration: the `RUN:` lines drive `clang_cc1` with `-fopenacc -emit-cir -fclangir` and verify emitted CIR text with `FileCheck`. The warning suppression is incidental test plumbing for OpenACC parsing.
- Important symbols: `DefaultOperators` models mixed-field reductions (`int`, `unsigned`, `float`, `double`, `bool`); `DefaultOperatorsNoFloats` narrows coverage to bitwise-legal fields. `acc_loop<T>()` is the main template under test; `uses()` forces instantiation with `DefaultOperators`.
- Core behaviors checked:
  - Scalar record reductions for `+`, `*`, `max`, `min`, `&&`, `||` and scalar no-float record reductions for `&`, `|`, `^`.
  - Array reductions over `T[5]` using `cir.for`, `array_to_ptrdecay`, and `cir.ptr_stride` to combine elementwise.
  - Array-section reductions like `someVarArr[2]` lowered with explicit bounds operands of type `!acc.data_bounds_ty`, using `acc.get_lowerbound`/`acc.get_upperbound`.
  - Record-field combination is fully expanded with `cir.get_member`, per-field load/op/store, and correct typed initial values.
- Dependencies and integration role: this file sits at the CIR/FileCheck layer, not runtime execution. It depends on stable CIR op names and OpenACC lowering contracts such as `acc.reduction.recipe`, reduction operator tags (`<add>`, `<mul>`, `<max>`, etc.), and the ABI-ish mangled naming scheme in recipe symbols (`@reduction_*__ZTS...`, `__ZTSA5_...`, `__Bcnt1__...`).
- Notable lowering details:
  - `bool` fields are not combined with native boolean arithmetic for `+`, `*`, `&`, `|`, `^`, `max`, `min`; they are cast through integer form and then cast back.
  - Logical reductions on numeric fields use truthiness casts (`int_to_bool`, `float_to_bool`) and then cast the boolean result back to the original storage type.
  - Identity values are type-specific and encoded explicitly: zero/one for arithmetic, extreme finite constants for `max`/`min`, all-ones for bitwise-and, and `false`/`true` for logical or min/max bool cases.
- Risks: this test is intentionally brittle against CIR textual churn. Small changes in constant spelling, recipe naming, `cir.ternary` structure, or index/u64 conversion strategy for bounds will fail it even if semantics stay correct. The `[1:1]` section forms are only instantiated, not explicitly checked in the visible `FileCheck` patterns.
- Study notes: use this file to understand how CIR currently decomposes aggregate OpenACC reductions into fieldwise recipes, how array sections are modeled through bound operands, and how Clang encodes mixed-type logical/bitwise semantics for aggregates.
