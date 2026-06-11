# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-inline-ops.cpp

Source group: `group-005078-60a7c0fa0d99`
Grouped report: `Docs/researches/groups/group-005078-60a7c0fa0d99_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-inline-ops.cpp`
Purpose: CIR codegen regression test for OpenACC reductions on a user-defined record type with overloaded operators, both as scalars and arrays/array sections. It checks that CIR prefers operator calls and destructor handling over primitive arithmetic lowering.

Important symbols/configuration:
- `HasOperatorsInline` defines fields `int i`, `unsigned u`, `float f`, `double d`, `bool b`, plus destructor and overloaded `operator+=`, `*=`, `&=`, `|=`, `^=`, `&&`, `||`, `<`, and assignment.
- `acc_compute<T>()` is instantiated as `HasOperatorsInline` and covers scalar reductions for `+`, `*`, `max`, `min`, `&`, `|`, `^`, `&&`, `||`, plus array and bounded array-section variants.
- `CHECK` lines verify mangled calls such as `_ZN18HasOperatorsInlinepLERS_` (`+=`), `_ZN18HasOperatorsInlineltERS_` (`<`), `_ZN18HasOperatorsInlineaSERS_` (`operator=`), and destructor `_ZN18HasOperatorsInlineD1Ev`.

Dependencies/integration role:
- Depends on the same OpenACC/CIR recipe machinery as the float test, but adds record layout and method-call lowering via `cir.get_member` and `cir.call`.
- Integrates OpenACC reduction identities with per-field initialization of aggregates: scalar recipes initialize each field directly, and array recipes initialize each element’s fields either by loop or repeated pointer-stride stores.
- Validates that recipe `destroy` regions are emitted for non-trivial types, including reverse-order destruction for arrays and bounds-aware reverse destruction for array sections.

Risks and edge cases covered:
- Correct reduction for records is operator-driven, not fieldwise combine logic; regressions would show up as missing method calls or invalid primitive ops.
- `max`/`min` for records rely on `operator<` plus assignment into `lhs`; this test checks that the chosen operand is assigned back rather than merely yielded.
- Logical reductions are unusual: `operator&&`/`operator||` return a record pointer/result, then the result is copied back with `operator=`. This catches lowering bugs where short-circuit-like record operators are mishandled.
- Bitwise `&` identities for floating members use all-ones FP bit patterns (`#cir.fp<0xFF...>`), which is ABI-sensitive and easy to regress if constant materialization changes.
- Array-section destroy regions count backward from `upperbound - 1` to `lowerbound`; this is important for C++ object lifetime correctness.

Study notes:
- Recipe names distinguish scalar, whole-array, and bounded-array forms exactly as in the float test, but with the record type spelling `ZTS18HasOperatorsInline`.
- Whole-array init for records alternates between loop-based initialization and explicit unrolled element setup, depending on operator case; this test is therefore also documenting current CIR canonicalization choices.
- The trailing unchecked `someVarArr[1:1]` pragmas are parser/lowering smoke coverage only in this file; the explicit FileCheck focus is on emitted recipe structure for scalar, full-array, and bounded single-count section forms.
