# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-int.cpp

Source group: `group-005085-672b73e82dde`
Grouped report: `Docs/researches/groups/group-005085-672b73e82dde_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-int.cpp`

Purpose: regression/codegen test for Clang CIR lowering of OpenACC `loop reduction(...)` clauses on `int` scalars, full arrays, and bounded array sections. The file is not testing runtime behavior; it uses empty `for` loops purely to force pragma lowering and then matches emitted CIR with `FileCheck`.

Important symbols/configuration:
- `// RUN:` invokes `clang_cc1` with `-fopenacc -emit-cir -fclangir` and checks output via `FileCheck`. The test fixes an x86_64 target and suppresses `-Wopenacc-self-if-potential-conflict`.
- `template<typename T> void acc_loop()` defines the reduction cases, but `uses()` only instantiates `acc_loop<int>()`; all checked symbol manglings are therefore `int`-specific, e.g. `@reduction_add__ZTSi`.
- Scalar reductions validate `acc.reduction.recipe` emission for `+`, `*`, `max`, `min`, `&`, `|`, `^`, `&&`, `||`, including both `init` and `combiner` regions.
- Array reductions on `someVarArr[5]` validate whole-array recipes such as `@reduction_add__ZTSA5_i`, with elementwise combining expressed as `cir.for` plus `array_to_ptrdecay` and `cir.ptr_stride`.
- Partial array-section reductions on `someVarArr[2]` validate bounded recipes (`__Bcnt1__...`) that take `!acc.data_bounds_ty` and derive iteration limits with `acc.get_lowerbound` / `acc.get_upperbound`.
- The trailing `someVarArr[1:1]` pragma block has no `CHECK` lines; visible evidence suggests these cases are present to ensure continued successful lowering/parsing rather than exact IR shape checking.

Dependencies and visible lowering contracts:
- Depends on Clang CIR/OpenACC dialect ops: `acc.reduction.recipe`, `acc.yield`, `acc.get_lowerbound`, `acc.get_upperbound`, `cir.alloca`, `cir.load`, `cir.store`, `cir.add/mul/and/or/xor`, `cir.cmp`, `cir.ternary`, `cir.cast`, `cir.for`, `cir.ptr_stride`.
- Encodes identity values explicitly:
  - `+`, `|`, `^`, `||`: zero
  - `*`, `&&`: one
  - `max`: `INT_MIN`
  - `min`: `INT_MAX`
  - `&`: all ones / `-1`
- Logical reductions are checked as short-circuit-like CIR: `int_to_bool`, `cir.ternary`, then `bool_to_int`.

Integration role:
- Acts as a golden IR test for the CIR OpenACC lowering pipeline. It specifies how front-end OpenACC reduction clauses should materialize into reduction recipes, including naming, region signatures, pointer types, bound passing, and elementwise array-section handling.

Risks:
- Very brittle by design: exact op ordering, temporary names, integer widths (`!s32i`, `!s64i`, `!u64i`), and mangled recipe names are all locked in.
- Coverage is intentionally narrow: only `int`, fixed-size array length `5`, and one bounded-section shape are actually checked.
- The unchecked `[1:1]` cases leave a gap if their exact CIR form regresses while still compiling.

Study notes:
- Read this as a specification of emitted CIR, not C++ semantics.
- The distinction between whole-array and bounded-section reductions is important: whole arrays use fixed trip counts, while bounded sections add `!acc.data_bounds_ty` parameters and derive loop bounds dynamically.
- `uses()` is essential: without the `int` instantiation, the template body would not force emission of the checked `int` recipes.
