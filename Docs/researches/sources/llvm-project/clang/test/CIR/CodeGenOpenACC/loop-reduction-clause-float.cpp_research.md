# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-float.cpp

Source group: `group-005083-57b18810aa32`
Grouped report: `Docs/researches/groups/group-005083-57b18810aa32_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-float.cpp`
- Purpose: focused CIR OpenACC lowering test for `float` reductions, covering scalar `float`, full `float[5]` arrays, and bounded array sections. It is the primitive-type counterpart to the aggregate test.
- Configuration: same `clang_cc1`/`FileCheck` harness as the other file, targeting textual CIR emission under OpenACC.
- Important symbols: `acc_loop<T>()` is instantiated only through `uses()` with `T = float`. `someVar` exercises scalar recipes; `someVarArr` exercises whole-array and bounded-section recipes.
- Core behaviors checked:
  - Scalar recipes for `+`, `*`, `max`, `min`, `&&`, `||`.
  - Whole-array recipes where initialization is either `#cir.zero` or explicit constant arrays, and combination is emitted as a counted `cir.for` over five elements.
  - Section recipes such as `someVarArr[2]`, where init and combiner take a bounds operand and iterate from lowered bound to upper bound.
- Dependencies and integration role: this test verifies primitive float lowering in CIR without record expansion. It depends on OpenACC reduction recipe generation, CIR float constants/casts, `!acc.data_bounds_ty` for slices, and recipe symbol naming like `@reduction_add__ZTSf`, `@reduction_*__ZTSA5_f`, and `__Bcnt1__` for bounded sections.
- Notable lowering details:
  - `max`/`min` use explicit finite float extremes rather than abstract intrinsics.
  - Logical reductions convert float values to boolean with `float_to_bool`, perform short-circuit-style `cir.ternary`, then cast the boolean result back with `bool_to_float`.
  - Section initialization is scalar-per-element inside a loop, unlike some whole-array cases that use a single constant aggregate store.
- Risks: this test is also highly text-sensitive. It locks in exact constant formatting, loop structure, bounds conversion through `builtin.unrealized_conversion_cast`, and the current choice to re-materialize logical reductions via casts and ternaries. The visible prompt again shows `[1:1]` uses without corresponding explicit `FileCheck` assertions.
- Study notes: this file is the simpler reference for reading CIR OpenACC reduction recipes before moving to aggregate cases. Compare it with the record test to isolate which lowering patterns are generic to reductions and which are specific to aggregate decomposition.
