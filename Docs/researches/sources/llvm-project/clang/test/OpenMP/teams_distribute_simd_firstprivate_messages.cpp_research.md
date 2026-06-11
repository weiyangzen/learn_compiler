# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_firstprivate_messages.cpp

Source group: `group-006009-797604dd8d40`
Grouped report: `Docs/researches/groups/group-006009-797604dd8d40_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_firstprivate_messages.cpp`
Purpose: negative semantic coverage for `firstprivate` on `target teams distribute simd`, with OpenMP 4.5 and newer behavior split through `omp4`/`omp5` verify prefixes.

Important symbols/configuration:
- `// RUN:` pairs test both `-fopenmp` and `-fopenmp-simd`, with `-fopenmp-version=45` for the `omp4` expectations.
- `xxx()` checks the uninitialized-use warning path for `firstprivate(fp)`.
- The class set is constructed to trigger specific copyability rules:
  - `S1` incomplete type
  - `S2` copyable const object/static members
  - `S3` lacks a usable copy from `const S3`
  - `S4` copy ctor inaccessible
  - `S5` copy ctor inaccessible but public converting ctor exists
  - `S6` simple default-constructible type
- `h` is `threadprivate`, used to test forbidden firstprivate usage.

Dependencies and integration role:
- Depends on Clang OpenMP parser/sema plus version-specific diagnostics.
- Exercises clause parsing, variable-name requirements, object completeness/copy-construction rules, interaction with `allocate`, and data-sharing conflicts.

Risks:
- Many lines intentionally stack multiple malformed clauses, so parser recovery changes can cascade into many expectation updates.
- Version-tagged notes (`omp4-note`, `omp5-note`) make this sensitive to specification interpretation changes.

Study notes:
- `firstprivate` requires actual variable names, not expressions like `argv[1]` or ternaries.
- It rejects incomplete types and types without a usable copy path from the source object.
- Arrays are accepted only if element copies are valid; `ba` passes, `ca` fails because `S3` copy construction is invalid.
- It cannot be combined on the same variable with `private` or `lastprivate`, and the loop iteration variable is predetermined `linear`, so `firstprivate(i)` on the associated loop variable is illegal.
- `threadprivate`/thread-local variables cannot be `firstprivate`.
