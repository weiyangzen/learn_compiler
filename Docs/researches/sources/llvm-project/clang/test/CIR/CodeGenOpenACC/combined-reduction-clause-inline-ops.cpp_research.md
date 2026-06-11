# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-inline-ops.cpp

Source group: `group-005072-77f748ffa4f8`
Grouped report: `Docs/researches/groups/group-005072-77f748ffa4f8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-inline-ops.cpp`

Purpose: CIR codegen test for OpenACC combined reductions on a user-defined record type with overloaded operators. It checks that CIR uses operator calls, memberwise identity initialization, and destructor cleanup for both scalars and arrays.

Important symbols/configuration:
- `HasOperatorsInline` declares fields `i`, `u`, `f`, `d`, `b`, plus destructor, assignment, comparison, arithmetic/bitwise/logical compound operators, and logical operator overloads.
- `acc_combined<T>()` is instantiated as `acc_combined<HasOperatorsInline>()` by `uses()`.
- Scalar checks cover `+`, `*`, `max`, `min`, `&`, `|`, `^`, `&&`, `||`.
- Array checks cover whole arrays and bounded array sections `someVarArr[2]`; trailing `[1:1]` cases are compile-only smoke coverage.
- Expected calls are matched by mangled names such as destructor `@_ZN18HasOperatorsInlineD1Ev`, `operator+=`, `operator<`, and `operator=`.

Dependencies:
- Same OpenACC/CIR/FileCheck infrastructure as the float test.
- Correct C++ operator resolution/mangling in CIR emission.
- Record layout knowledge in checks: identities are stored by `cir.get_member` into specific fields.

Integration role:
- Validates CIR lowering for non-primitive reductions where the combiner is not a built-in arithmetic op.
- Ensures reduction recipes can model:
  - scalar record init + combiner + destroy,
  - elementwise array-record reduction,
  - bounded array-section init/combiner/destroy with explicit bound loops.

Risks:
- Very brittle to ABI/layout changes: checks depend on exact mangled names and `cir.get_member` indices.
- Destructor coverage is important; missing destroy regions would leak semantic cleanup, but this file only checks emitted calls, not runtime behavior.
- Array init style varies: some recipes use loops with temporary iterators, others appear fully unrolled by element. Optimizer/codegen changes could force large test churn.
- `&&`/`||` on the record rely on overloaded operators followed by assignment back into the lhs object; that sequence is easy to regress.
- `[1:1]` section cases again have no detailed `CHECK`, so they only guard compilation.

Study notes:
- Identity values are derived memberwise from field types, not from a default constructor:
  - `+`/`|`/`^`: zeros,
  - `*`/`&&`: ones/`true`,
  - `&`: all-ones patterns,
  - `max`/`min`: per-field extrema.
- `max`/`min` combiner logic is `operator<` + `cir.ternary` + `operator=`, which mirrors source-level “pick one object, then assign”.
- Scalar recipes include explicit `destroy` regions; array recipes destroy each element, and bounded array-section destroy regions iterate from upper bound down to lower bound.
- This file is a good reference for how CIR reduction recipes encode C++ object lifecycle in OpenACC lowering, not just arithmetic combination.
