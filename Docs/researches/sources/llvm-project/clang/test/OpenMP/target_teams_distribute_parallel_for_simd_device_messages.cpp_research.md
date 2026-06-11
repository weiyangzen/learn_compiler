# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_device_messages.cpp

Source group: `group-005957-939734977aee`
Grouped report: `Docs/researches/groups/group-005957-939734977aee_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_device_messages.cpp`

- Purpose: negative and boundary-case test for the `device(...)` clause on `#pragma omp target teams distribute parallel for simd` under OpenMP 5.2.
- Important configuration: `// RUN:` lines execute `%clang_cc1 -verify` with `-fopenmp` and `-fopenmp-simd`, both at `-fopenmp-version=52`. All expectations use the default `expected-error/warning/note` tags.
- Important symbols:
  - `foo()` and loop scaffolding give the directive a concrete statement.
  - `int i, z;` provides valid integral expressions and one uninitialized-but-accepted arithmetic form.
  - `struct S1;` triggers type/value lookup failure.
  - Expressions test clause semantics: empty/malformed parentheses, duplicate `device` clauses, non-integral pointer/float expressions, special constants `-1` and `-2`, and invalid negative constant `-3`.
- Dependencies: Clang OpenMP sema for `device` clause validation, LLVM `-verify` harness, and OpenMP 5.2 special-device constants semantics (`omp_initial_device`, `omp_invalid_device`) encoded as accepted literal values.
- Integration role: locks down parser and semantic behavior for `device` on this combined directive, including duplicate-clause rejection and constant-range checks relevant to target offloading selection.
- Risks:
  - Acceptance of raw literals `-1` and `-2` is policy-sensitive; if implementation changes to require named constants or alters diagnostic wording, this test will break.
  - The `device(argc + argc + z)` case depends on semantic acceptance of a general integral expression even when not a constant expression.
  - As with other `-verify` tests, minor diagnostic phrasing changes can cause churn.
- Study notes:
  - The clause requires an integral or unscoped enum expression, not pointers or floating-point values.
  - Duplicate `device` clauses are explicitly rejected on the same directive.
  - Special negative values are narrowly permitted: `-1` and `-2` only; more negative constants must diagnose.
