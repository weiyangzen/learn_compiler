# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_firstprivate_messages.cpp

Source group: `group-005951-c58928dc9595`
Grouped report: `Docs/researches/groups/group-005951-c58928dc9595_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_firstprivate_messages.cpp`
- Purpose: negative/diagnostic test for `#pragma omp target teams distribute parallel for firstprivate(...)`, plus one warning case for uninitialized capture and one allocator-trait warning.
- Configuration: `// RUN:` lines exercise both `-fopenmp` and `-fopenmp-simd` under `-verify` and `-Wuninitialized`; diagnostics are encoded with `expected-error`, `expected-warning`, and `expected-note`.
- Important symbols: small helper functions `foo`, `foobool`, `xxx`; type fixtures `S1`..`S6`; global/thread-local cases `a`, `b`, `ba`, `c`, `ca`, `f`, and `h` with `#pragma omp threadprivate(h)`.
- Dependency surface: relies on Clang’s OpenMP parser/semantic analysis, C++ copy-constructor rules, incomplete-type handling, threadprivate restrictions, and allocator clause parsing (`uses_allocators`, `allocate`, `omp_*_mem_alloc` handles).
- Integration role: validates that `firstprivate` rejects malformed syntax, non-variables, incomplete types, non-copyable const objects, loop induction variables with predetermined privacy, conflicts with `private`/`lastprivate`, and threadprivate variables.
- Risks/edge cases covered: uninitialized `fp` warning in `xxx`, array/object copy construction (`ba`, `ca`), static members (`S2::S2s`, `S2::S2sc`), allocator misuse on target teams distribute parallel for, and reference/induction-variable interactions (`i`, `j`).
- Study notes: `S3` is the key copyability trap because it only has `S3(S3&)`, so copying `const S3` for `firstprivate` fails; `S4`/`S5` distinguish inaccessible copy constructors from valid public constructors; `firstprivate(i)` is legal unless `i` is the associated loop variable of that directive.
