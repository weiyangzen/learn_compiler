# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-default-ops.c

Source group: `group-005076-2bc89c4a3124`
Grouped report: `Docs/researches/groups/group-005076-2bc89c4a3124_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-default-ops.c`

- Purpose: CIR regression test for OpenACC `reduction(...)` on aggregates where the compiler derives per-field default reduction behavior for structs, arrays of structs, and bounded array sections.
- Configuration: compiled as C23 with `%clang_cc1 -fopenacc -emit-cir -fclangir -std=c23`, output saved to `%t.cir`, then checked with `FileCheck`.
- Important symbols:
  - Aggregate fixtures: `struct DefaultOperators` (`int`, `unsigned`, `float`, `double`, `bool`) and `struct DefaultOperatorsNoFloats` (`int`, `unsigned`, `bool`).
  - Generated `acc.reduction.recipe` symbols cover `add`, `mul`, `max`, `min`, `iand`, `ior`, `xor`, `land`, and `lor`.
  - `acc_compute()` exercises whole-struct reductions, whole-array reductions, single-element array sections (`[2]`), and slice syntax (`[1:1]`).
- Dependencies visible here:
  - CIR aggregate/member ops: `cir.get_member`, `cir.const_record`, `cir.const_array`, `cir.cast bitcast`, `cir.ptr_stride`, `cir.ternary`.
  - Type-conversion ops are central: `bool_to_int`, `int_to_bool`, `int_to_float`, `float_to_bool`, integral casts.
  - OpenACC bounded sections depend on `acc.data_bounds_ty`, `acc.get_lowerbound`, and `acc.get_upperbound`.
- Integration role:
  - Validates compiler-generated reduction identities and combiners for aggregate types instead of scalar-only lowering.
  - Confirms fieldwise lowering rules:
    - arithmetic fields use arithmetic ops,
    - bitwise reductions apply only to integer/bool aggregates,
    - logical reductions short-circuit through `cir.ternary`,
    - `bool` fields are normalized through integer casts for non-logical ops.
  - Confirms array reductions are implemented as explicit loops over elements, and bounded-section reductions limit both init and combiner to the selected range.
- Risks and brittleness:
  - Literal identity constants for `max`/`min` are target- and representation-sensitive, especially floating-point extrema and unsigned all-ones values.
  - Anonymous-record bitcasts (`!rec_anon_struct`, `!rec_anon_struct1`) make the test sensitive to layout/lowering refactors.
  - `bool` treatment is subtle: `+`, `*`, bitwise ops, and `max`/`min` all route through integer conversions, so semantic drift here would be easy to introduce.
  - The final `[1:1]` reduction pragmas are smoke coverage only in this file; they are present without detailed `FileCheck` assertions nearby.
- Study notes:
  - Whole-struct identities are emitted either as zero records or explicit record constants with per-field neutral elements.
  - Whole-array identities are emitted as `cir.const_array` for fixed-size full-array reductions, but bounded-section recipes initialize selected elements with loops instead.
  - `land` and `lor` are lowered with explicit short-circuit ternaries rather than plain bitwise combination.
  - Bounded recipes named `__Bcnt1__...` take bounds as extra recipe arguments and reuse the same memberwise combiner logic inside bounds-controlled loops.
