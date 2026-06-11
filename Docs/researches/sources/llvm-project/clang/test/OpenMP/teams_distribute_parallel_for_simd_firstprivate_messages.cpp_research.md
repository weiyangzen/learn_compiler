# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_firstprivate_messages.cpp

Source group: `group-006001-a2192d94cbc3`
Grouped report: `Docs/researches/groups/group-006001-a2192d94cbc3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_firstprivate_messages.cpp`
- Purpose: negative/edge-case semantic test for `firstprivate` on the same combined OpenMP directive, with some version-sensitive expectations.
- Configuration: `RUN:` lines verify both OpenMP 4.5 and newer/default behavior (`omp4` vs `omp5` tags), under both `-fopenmp` and `-fopenmp-simd`; warnings for uninitialized use are enabled.
- Important symbols: `xxx()` isolates the warning for uninitialized `fp`; `S1`..`S6` model incomplete types, inaccessible/non-const copy constructors, and constructibility constraints; `omp_default_mem_alloc` drives `allocate` parsing; `h` is `threadprivate`; `j` is a reference alias to the loop variable.
- Covered diagnostics: missing/empty clause syntax, bad expressions where variable names are required, allocator-clause parse recovery, incomplete-type `firstprivate`, failed copy construction (`S3`, `ca`), threadprivate prohibition, and conflicts with `private`, `lastprivate`, and the loop iteration variable’s predetermined data-sharing status. Accepted cases such as arrays `ba`/`da` and static data members `S2::S2s`/`S2::S2sc` are also present.
- Dependencies/integration: exercises Clang Sema for OpenMP clause parsing, C++ copy-constructibility checks, data-sharing rules, and version-specific note selection.
- Risks/study notes: diagnostics here are intentionally fine-grained and version-tagged, so wording or note-source changes will break the test. The most useful study path is: syntax recovery first, then type/copy rules, then OpenMP data-sharing conflicts.
