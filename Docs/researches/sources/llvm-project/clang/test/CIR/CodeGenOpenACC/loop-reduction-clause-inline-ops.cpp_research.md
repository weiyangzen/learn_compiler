# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-inline-ops.cpp

Source group: `group-005084-d8fee95aace9`
Grouped report: `Docs/researches/groups/group-005084-d8fee95aace9_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-inline-ops.cpp`

Purpose: Clang CIR/OpenACC codegen test that verifies `#pragma acc loop reduction(...)` lowers correctly for a user-defined record type with inline-declared operators, for scalars, full arrays, and bounded array sections.

Important symbols and configuration:
- `// RUN:` invokes `clang_cc1` with `-fopenacc -emit-cir -fclangir` and pipes output to `FileCheck`; this is a pure lowering test, not a runtime test.
- `struct HasOperatorsInline` defines mixed-field state (`int`, `unsigned`, `float`, `double`, `bool`) plus declared operators used by reduction lowering:
  - `operator+=`, `operator*=`, `operator&=`, `operator|=`, `operator^=`
  - `operator&&`, `operator||`
  - `operator<` for `min`/`max`
  - assignment operator and destructor
- `template<typename T> void acc_loop()` is the driver. It creates `T someVar;` and `T someVarArr[5];` and applies many OpenACC reduction clauses over them.
- `void uses()` instantiates `acc_loop<HasOperatorsInline>()`, forcing emission/checking for this specific type.

What is being checked:
- Scalar reductions on `someVar` for `+`, `*`, `max`, `min`, `&`, `|`, `^`, `&&`, `||`.
- Array reductions on `someVarArr` with the same operators, verifying elementwise init/combine/destroy logic for `!cir.array<!rec_HasOperatorsInline x 5>`.
- Bounded-array-section reductions like `someVarArr[2]`, which introduce `!acc.data_bounds_ty` and loops over lower/upper bounds in init/combine/destroy recipes.
- Final `someVarArr[1:1]` pragmas appear to ensure parsing/instantiation reaches the function end, but this excerpt has no explicit `FileCheck` expectations for those cases.

Dependencies and lowering contracts visible here:
- Depends on CIR ops such as `cir.alloca`, `cir.get_member`, `cir.store`, `cir.ptr_stride`, `cir.for`, `cir.do`, `cir.ternary`, `cir.call`.
- Depends on ACC dialect constructs: `acc.reduction.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`, `acc.yield`.
- ABI-sensitive expectations are hardcoded through mangled operator/destructor names such as:
  - `_ZN18HasOperatorsInlinepLERS_` for `operator+=`
  - `_ZN18HasOperatorsInlinemLERS_` for `operator*=`
  - `_ZN18HasOperatorsInlineltERS_` for `operator<`
  - `_ZN18HasOperatorsInlineaSERS_` for assignment
  - `_ZN18HasOperatorsInlineD1Ev` for destructor
- Field initialization identities are checked per member type:
  - additive/or/xor/logical-or: zero/false
  - multiplicative/logical-and: one/true
  - bitwise-and: all-ones / `true`
  - `max`: lowest representable values / `false`
  - `min`: largest representable values / `true`

Integration role:
- Acts as a regression test for CIR’s OpenACC reduction recipe generation when the reduction type is non-primitive and requires operator calls rather than builtin arithmetic.
- Covers three integration paths: scalar object reduction, full fixed-size array reduction, and bounded subsection reduction with runtime bounds metadata.
- Also checks destruction behavior for temporary reduction storage, especially reverse-order element destruction for arrays and bounded reverse loops for sections.

Risks and brittleness:
- Very brittle against intentional CIR textual changes: field indices (`[0]`, `[1]`, `[2]`, `[4]`, `[5]`), loop shapes, temporary names, and recipe structure are all asserted closely.
- Relies on exact Itanium mangled names for overloaded operators and destructor symbols, so ABI spelling changes or operator lowering refactors will break the test.
- Record layout/member indexing is assumed directly in checks; any padding/layout representation change in CIR printing could invalidate many assertions.
- The `&&`/`||` reductions are not pure in-place combiners here: they call `operator&&`/`operator||`, then assign the result back with `operator=`. That behavior is explicitly locked in and could be controversial if semantics are later refactored.
- The excerpt does not show explicit checks for the trailing `[1:1]` section cases, so coverage for those pragmas may currently be indirect.

Study notes:
- This file is useful for understanding how OpenACC reductions over class types are modeled as reduction recipes with three phases: `init`, `combiner`, `destroy`.
- The array-section cases are the most informative part for bounds-aware lowering: they show how `acc.data_bounds_ty` is unpacked into lower/upper bounds and threaded through all recipe phases.
- `min`/`max` for record types are implemented by comparing whole objects via `operator<` and then assigning the selected operand, not by fieldwise primitive comparison.
- Full-array init is emitted two different ways in this excerpt:
  - generic iteration with a temporary pointer and `cir.do`
  - explicit per-element stores for some recipes
  This suggests recipe generation may vary by operator/path and is worth comparing with adjacent tests.
