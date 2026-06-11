# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-int.c

Source group: `group-005079-2f0bdec50ca2`
Grouped report: `Docs/researches/groups/group-005079-2f0bdec50ca2_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-int.c`

Purpose: regression test for Clang CIR OpenACC codegen of `reduction` clauses on plain `int`, fixed-size `int[5]`, and bounded array sections. It compiles with `-fopenacc -emit-cir -fclangir` and uses `FileCheck` to lock down emitted `acc.reduction.recipe` IR.

Important symbols/configuration:
- `acc_compute()` is only a carrier for pragma coverage.
- `// RUN:` lines define the test contract: frontend-only CIR emission on `x86_64-linux-pc`, then textual IR matching.
- Scalar recipes checked: `add`, `mul`, `max`, `min`, `iand`, `ior`, `xor`, `land`, `lor`.
- Array recipes checked for whole arrays (`someVarArr`) and bounded sections (`someVarArr[2]`), including generated symbol names like `@reduction_add__ZTSA5_i` and bounded variants like `@reduction_add__Bcnt1__ZTSA5_i`.
- Expected CIR ops include `cir.alloca`, `cir.const`, `cir.load/store`, `cir.add/mul/and/or/xor`, `cir.cmp`, `cir.ternary`, `cir.cast`, `cir.for`, `cir.ptr_stride`, `acc.get_lowerbound`, `acc.get_upperbound`, and `acc.yield`.

Dependencies:
- OpenACC pragma parsing and lowering.
- CIR dialect ops plus ACC dialect support for reduction recipes and bounds metadata.
- LLVM `FileCheck` pattern matching.

Integration role:
- Verifies identity-element initialization for each reduction kind:
  `0`, `1`, `INT_MIN`, `INT_MAX`, `-1`, boolean-like `0/1`.
- Verifies scalar logical reductions lower through `int_to_bool` / `bool_to_int` plus short-circuit-like `cir.ternary`.
- Verifies whole-array reductions lower as explicit elementwise loops over extent `5`.
- Verifies bounded array-section reductions use runtime bounds via `!acc.data_bounds_ty`, with init and combiner loops scoped to lower/upper bounds.

Risks:
- Extremely brittle by design: changes to recipe naming, location printing, temporary names, loop structure, or canonicalization can break it even if semantics stay correct.
- `someVarArr[1:1]` pragmas are present without per-pragma checks; they only contribute to end-to-end recipe-generation coverage indirectly.
- Test covers only signed 32-bit integer behavior and fixed extent `5`; no coverage for other integer widths, signedness, dynamic extents, or target-specific lowering differences.

Study notes:
- This file is useful for learning the intended CIR shape of OpenACC reductions before backend lowering.
- The bounded-section cases show the ABI-relevant interface for section reductions: extra `!acc.data_bounds_ty` operands and index-to-`!u64i` conversion.
- Scalar and array cases mirror each other closely; arrays just expand combiner/init logic into explicit `cir.for` loops.
