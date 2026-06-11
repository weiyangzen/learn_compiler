# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_shared_messages.cpp

Source group: `group-005999-9edf098ac41d`
Grouped report: `Docs/researches/groups/group-005999-9edf098ac41d_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_shared_messages.cpp`

Purpose: diagnostic coverage for the `shared(...)` clause on `#pragma omp teams distribute parallel for`, including syntax errors, invalid list items, and data-sharing conflicts.

Important symbols/configuration:
- `// RUN:` invokes `%clang_cc1 -verify` for both `-fopenmp` and `-fopenmp-simd`, with `-Wno-openmp-mapping` and `-Wuninitialized`.
- Test data types are crafted for semantic edge cases:
  - `struct S1; extern S1 a;` for incomplete-type handling.
  - `S2`, `S3`, `S4`, `S5` vary mutability, copy constructors, and accessibility.
  - `h` and `A::x` are marked `#pragma omp threadprivate`.
- `main` declares scalars, arrays, references, and class instances, then applies `shared(...)` in many combinations.

Dependencies:
- Depends on OpenMP clause parsing and data-sharing attribute analysis in Clang Sema.
- Uses threadprivate state and C++ type completeness/copyability rules to probe semantic validation.

Integration role:
- Verifies parser diagnostics for missing parentheses, empty lists, trailing commas, and non-variable expressions.
- Verifies semantic rejection of:
  - type names instead of variables,
  - incomplete types in `shared`,
  - array subscripts / ternaries instead of variable names,
  - `threadprivate` / thread-local variables,
  - conflicts with `private` and `firstprivate`.
- Also confirms ordinary variables, references, arrays, and certain class objects are accepted in `shared`.

Risks:
- The test couples OpenMP data-sharing rules with C++ object semantics; if Clang changes when it requires a complete type for `shared`, several assertions will move together.
- `threadprivate` diagnostics are asserted with exact wording and notes, so note-source changes can fail the test.
- Some accepted cases (`shared(e, g)`, `shared(j)`) serve as “no diagnostic” coverage and are easy to overlook when refactoring.

Study notes:
- This file is useful for understanding what Clang considers a valid “variable name” in clause parsing versus what later fails semantically.
- The contrast between `shared(i)` after `private(i)` / `firstprivate(i)` and standalone `shared(i)` is the clearest signal of data-sharing conflict resolution.
- Arrays `ba`, `ca`, `da` are accepted directly, which matters when comparing `shared` behavior with stricter clauses like `aligned`.
