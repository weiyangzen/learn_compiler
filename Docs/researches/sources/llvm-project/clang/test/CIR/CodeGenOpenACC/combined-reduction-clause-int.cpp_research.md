# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-int.cpp

Source group: `group-005073-9328357e74a9`
Grouped report: `Docs/researches/groups/group-005073-9328357e74a9_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-int.cpp`

Purpose: regression test for Clang CIR lowering of OpenACC `parallel loop reduction(...)` clauses on `int`, fixed-size `int[5]`, and array sections. The `RUN:` lines compile with `-fopenacc -emit-cir -fclangir` and verify the emitted CIR using `FileCheck`.

Important symbols/configuration:
- `template<typename T> void acc_combined()` is the test driver; it declares `someVar` and `someVarArr[5]` and applies many `#pragma acc parallel loop reduction(...)` variants.
- `void uses() { acc_combined<int>(); }` forces the checked instantiation to `int`, matching mangled recipe names like `@reduction_add__ZTSi` and array forms like `@reduction_add__ZTSA5_i`.
- Checked reductions cover scalar and array forms for `+`, `*`, `max`, `min`, `&`, `|`, `^`, `&&`, `||`.
- Array-section checks for `someVarArr[2]` verify bounded recipes with `!acc.data_bounds_ty`, `acc.get_lowerbound`, `acc.get_upperbound`, and `builtin.unrealized_conversion_cast`.

Dependencies and emitted IR patterns:
- Depends on Clang OpenACC front-end behavior, CIR ops (`cir.alloca`, `cir.load`, `cir.store`, `cir.for`, `cir.ptr_stride`, `cir.ternary`, casts), ACC ops (`acc.reduction.recipe`, `acc.yield`), and LLVM lit/FileCheck infrastructure.
- Scalar recipes check identity initialization and combiner logic directly on `!cir.ptr<!s32i>`.
- Full-array recipes lower combiners as explicit element-wise `cir.for` loops after `array_to_ptrdecay` plus `ptr_stride`.
- Logical reductions lower through `int_to_bool` / `bool_to_int`, showing CIR models `&&` and `||` with ternary-based short-circuit structure rather than raw bitwise ops.

Integration role:
- This file anchors CIR CodeGen coverage for OpenACC combined reductions, especially recipe construction and combiner generation.
- It also validates ABI/tooling-relevant details in emitted symbol naming and type shapes for scalar vs array vs bounded-section reductions.

Risks:
- Heavy `CHECK-NEXT` usage makes the test brittle against harmless CIR formatting or instruction reordering.
- Coverage is effectively `int`-only despite templating; other element types and signedness behaviors are not exercised here.
- `someVarArr[1:1]` pragmas are present but not individually checked, so that syntax is only indirectly covered by successful compilation and the later function check.
- Constants such as `-2147483648`, `2147483647`, `-1`, and `1` encode `int` identities explicitly; changes in canonical constant spelling could break checks.

Study notes:
- Compare three lowering modes: scalar reduction, whole-array reduction, and bounded array-section reduction.
- For bounded sections, initialization and combine loops are scoped by dynamic bounds metadata, not hardcoded indices.
- `max`/`min` are implemented with `cir.cmp lt` plus `cir.ternary`, while arithmetic/bitwise reductions use direct binary CIR ops.
