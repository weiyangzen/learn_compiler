# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-float.c

Source group: `group-005077-2079795ea4a2`
Grouped report: `Docs/researches/groups/group-005077-2079795ea4a2_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-float.c`

Purpose: Narrower CIR/FileCheck regression test for OpenACC reductions on scalar `float` and `float[5]`. It validates the primitive-type lowering path separately from aggregate-member expansion.

Important symbols/configuration:
- `// RUN:` uses the same `clang_cc1` CIR/OpenACC pipeline as the C++ test.
- `void acc_compute()` declares `float someVar; float someVarArr[5];` and applies `reduction` clauses for `+`, `*`, `max`, `min`, `&&`, `||`, plus array and bounded-array-section forms.
- Scalar recipe names use `ZTSf`; array names use `ZTSA5_f`; bounded-section variants add `Bcnt1`.
- Scalar `init` regions verify the correct float identities:
  - `+` -> `0.0`
  - `*` and `&&` -> `1.0`
  - `max` -> large negative float
  - `min` -> large positive float
  - `||` -> `0.0`
- Scalar combiners validate:
  - arithmetic via direct `cir.add` / `cir.mul`
  - `max` / `min` via `cir.cmp lt` plus `cir.ternary`
  - logical reductions via `float_to_bool`, `cir.ternary`, then boolean back-conversion through `bool_to_int` and `int_to_float`
- Whole-array reductions lower as counted `cir.for` loops over 5 elements using decay + stride.
- Bounded array-section reductions accept `!acc.data_bounds_ty` and initialize/combine only within runtime bounds from `acc.get_lowerbound` / `acc.get_upperbound`.

Dependencies and integration role:
- Depends on the same CIR/OpenACC ops as the C++ test, but without record-member logic.
- Serves as a baseline for primitive floating-point lowering, likely complementary to the aggregate test: if this fails, the issue is probably in scalar/array recipe generation rather than record expansion.

Risks:
- Float extreme constants are printed textually (`3.4...E+38`), so formatting or precision policy changes can cause noisy failures.
- Logical reductions encode float truthiness through integer intermediates, which is semantically important and easy to regress if cast lowering is simplified.
- Array and bounded-array checks assume a canonical loop shape and bound-cast sequence; any optimizer/canonicalizer change in CIR emission may require broad test updates.
- As in the C++ file, `[1:1]` cases are present with no detailed visible `CHECK`s, suggesting coverage for later emitted output ordering more than exact local structure.

Study notes:
- This file is the simplest reference for how each OpenACC default reduction operator maps to CIR for floating types.
- The scalar vs array pairs make it easy to isolate what extra machinery array reductions add: decay, stride, loop induction, and optional runtime bounds.
- Logical reductions here are a good reference for truthiness lowering on non-boolean numeric types.
