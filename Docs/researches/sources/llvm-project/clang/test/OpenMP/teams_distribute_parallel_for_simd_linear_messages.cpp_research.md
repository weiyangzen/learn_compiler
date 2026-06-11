# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_linear_messages.cpp

Source group: `group-006003-f7bf96d33c59`
Grouped report: `Docs/researches/groups/group-006003-f7bf96d33c59_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_linear_messages.cpp`
Purpose: diagnostic test for `linear` on `teams distribute parallel for simd`, focusing on clause syntax, distribute-specific restrictions, type requirements, and OpenMP 5.2 diagnostics.

Important symbols/configuration:
- `RUN:` lines cover `-fopenmp` and `-fopenmp-simd`, with extra `omp52` expectations under `-fopenmp-version=52 -DOMP52`.
- `xxx` checks regular frontend warnings still surface inside OpenMP clauses (`step_sz` uninitialized).
- `test_linear_colons()` stresses colon parsing and namespace/static-member forms like `B::ib`, `B::bfoo()`, `::z`, `X::x`.
- `test_template` and `test_warn<LEN>` verify type/step diagnostics under instantiation, including zero-step warning.
- Shared helper types mirror invalid operands: incomplete `S1`, non-integral class objects, `threadprivate` `h`, and alias `C::x`.

Dependencies:
- Clang OpenMP parser/sema for `linear`, plus generic C++ name lookup and overload resolution diagnostics.
- Uses `omp_default_mem_alloc` in malformed `allocate` syntax coverage.

Integration role:
- Locks down a key rule visible in this file: on `distribute` directives, only loop iteration variables are allowed in `linear`.
- Also ensures clause parser robustness around nested-name-specifier colons and malformed expressions.

Risks:
- Some failures depend on multiple overlapping diagnostics from C++ parsing and OpenMP sema, which can be fragile.
- Version-specific expectations (`omp52`) can need churn if spec interpretation changes.

Study notes:
- This file is useful for separating two validation layers: first “is this a variable/loop-var?” then “is its type integral or pointer?”.
- The repeated template/non-template duplication suggests coverage for both immediate and instantiated diagnostics is intentional.
