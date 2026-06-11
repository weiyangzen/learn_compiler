# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_firstprivate_messages.cpp

Source group: `group-005959-22edca2739f7`
Grouped report: `Docs/researches/groups/group-005959-22edca2739f7_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_firstprivate_messages.cpp`

Purpose: Clang `-verify` regression test for `#pragma omp target teams distribute parallel for simd` with `firstprivate`, focused on parser and Sema diagnostics rather than runtime behavior.

- Important configuration:
  - `// RUN:` lines exercise both `-fopenmp` and `-fopenmp-simd`, with OpenMP 4.5 (`-fopenmp-version=45`) and default/OpenMP 5 mode, always under `-Wuninitialized`.
  - `#pragma omp requires dynamic_allocators` enables allocator-clause coverage.
  - `expected-*`, `omp4-*`, and `omp5-*` annotations pin exact diagnostics and version-specific behavior.

- Important symbols and test fixtures:
  - Allocator handles and constants such as `omp_default_mem_alloc` and `omp_thread_mem_alloc` support `allocate(...)` clause parsing/warning cases.
  - `xxx(int argc)` checks uninitialized `fp` copied via `firstprivate(fp)`.
  - `S1` is incomplete, `S3` has no usable `const` copy constructor, `S4`/`S5` have inaccessible copy constructors, and `S2` exposes static members; these model type-system edge cases for `firstprivate`.
  - `h` is marked `#pragma omp threadprivate(h)` to verify rejection of threadprivate variables in `firstprivate`.

- Dependencies:
  - Relies on Clang’s OpenMP front-end diagnostics, especially clause parsing, data-sharing analysis, copy construction checks, and loop variable predetermined attribute rules.
  - Uses only compiler test harness conventions; no runtime library behavior is exercised.

- Integration role:
  - Acts as negative/diagnostic coverage for one specific OpenMP combined directive.
  - Protects against regressions in interactions between `firstprivate` and `allocate`, `private`, `lastprivate`, loop iteration variables, array objects, static data members, incomplete types, and threadprivate storage.

- Risks and brittleness:
  - Highly sensitive to exact diagnostic wording and constructor overload-resolution notes.
  - Mixed `omp4`/`omp5` expectations mean behavior changes across OpenMP versions can break the test even if semantics improve.
  - The long malformed pragma with chained `allocate` fragments is intentionally dense and could be fragile if parser recovery changes.

- Study notes:
  - Valid cases include scalars/arrays like `da, z` and static members `S2::S2s`, `S2::S2sc`.
  - Invalid cases cover missing parentheses, empty clauses, non-variable expressions, incomplete/non-copyable types, threadprivate vars, and conflicts with `private`/`lastprivate`.
  - A key semantic rule under test is that the associated loop iteration variable is predetermined `linear`, so it cannot also be `private` or `firstprivate`.
