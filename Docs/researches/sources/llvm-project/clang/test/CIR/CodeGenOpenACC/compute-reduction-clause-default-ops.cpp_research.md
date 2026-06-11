# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-default-ops.cpp

Source group: `group-005077-2079795ea4a2`
Grouped report: `Docs/researches/groups/group-005077-2079795ea4a2_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-default-ops.cpp`

Purpose: CIR/FileCheck regression test for OpenACC `reduction` lowering on aggregate types and arrays. It exercises default reduction operators over a templated record type (`DefaultOperators`), a reduced record without floating fields (`DefaultOperatorsNoFloats`), whole arrays of those records, and bounded array sections such as `someVarArr[2]` / `someVarArr[1:1]`.

Important symbols/configuration:
- `// RUN:` drives `clang_cc1` with `-fopenacc -emit-cir -fclangir`, then validates emitted CIR with `FileCheck`.
- `DefaultOperators` mixes `int`, `unsigned`, `float`, `double`, `bool`; `DefaultOperatorsNoFloats` keeps only integer/boolean members for bitwise reductions.
- `template<typename T> void acc_compute()` is the main generator of test cases; `uses()` instantiates it with `DefaultOperators`, so only that specialization is required to appear in CIR.
- Expected recipes are named by operator and mangled type, e.g. `@reduction_add__ZTS16DefaultOperators`, array variants `@...__ZTSA5_16DefaultOperators`, and bounded-section variants `@...__Bcnt1__ZTSA5_...`.
- For whole-object reductions the checks verify both `init` and `combiner` regions:
  - `+`, `*` use zero/one identities.
  - `max`, `min` use per-field extreme constants.
  - `&`, `|`, `^` use all-ones or zero identities on integer/bool-only records.
  - `&&`, `||` use logical identities and explicit short-circuit-like `cir.ternary` lowering.
- Array reductions are expected to lower as `cir.for` loops over 5 elements, using `array_to_ptrdecay` plus `cir.ptr_stride`.
- Section reductions (`[2]`, later `[1:1]`) additionally pass `!acc.data_bounds_ty`, extract bounds via `acc.get_lowerbound` / `acc.get_upperbound`, cast bounds through `builtin.unrealized_conversion_cast`, and loop only over the selected region.

Dependencies and integration role:
- Depends on CIR/OpenACC dialect ops being emitted with stable names and shapes: `acc.reduction.recipe`, `acc.yield`, `acc.get_lowerbound`, `cir.alloca`, `cir.get_member`, `cir.add/mul/and/or/xor`, `cir.cmp`, `cir.ternary`, `cir.cast`, `cir.for`.
- Integrates compiler front-end semantics with CIR lowering: this is not runtime behavior, but a structural contract for codegen of reduction recipes over composite types and subarray bounds.

Risks:
- Highly brittle by design: changes to mangling, recipe naming, loop canonicalization, cast strategy, `cir.ternary` form, or constant formatting will break checks even if semantics stay correct.
- Bool handling is especially sensitive: arithmetic/bitwise reductions convert through `bool_to_int` / `int_to_bool`, while logical reductions use truthiness casts; any normalization change could invalidate many lines.
- Record-layout assumptions are embedded in repeated member indices `[0]..[4]`; field reordering or CIR member-access formatting changes would cascade.
- The `[1:1]` pragmas are present without nearby `CHECK` lines in the visible snippet, so they appear to ensure recipe emission continues through later cases rather than pinning detailed structure here.

Study notes:
- This file is useful as a matrix of “identity + combiner” expectations by operator category on aggregates.
- The bounded-section recipes show the extra ABI-ish argument shape for OpenACC data bounds.
- Compare whole-array vs bounded-array checks to see where CIR switches from fixed trip count (`5`) to runtime-derived lower/upper bounds.
