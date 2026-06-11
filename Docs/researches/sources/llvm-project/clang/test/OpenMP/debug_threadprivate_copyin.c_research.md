# Research: sources/llvm-project/clang/test/OpenMP/debug_threadprivate_copyin.c

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/debug_threadprivate_copyin.c`
- Purpose: checks debug info around `threadprivate` globals used in `copyin` clauses for an OpenMP parallel region.
- Important symbols/config: `gbl_dynamic_int`, `gbl_static_int`, `#pragma omp threadprivate(gbl_dynamic_int)`, outlined function `@main.omp_outlined_debug__`, `CHECK-NOT` forbidding debug declarations for copied-in global-address temporaries.
- Dependencies: OpenMP runtime APIs (`omp_set_num_threads`, `omp_get_*`), Clang outlined region generation, TLS/global handling.
- Integration role: ensures local user variables (`nt`, outlined thread IDs) still get debug info while implementation storage for threadprivate copies does not masquerade as user variables.
- Risks/study notes: distinguishes between user-visible vars and lowering-introduced address slots; easy place for debug pollution regressions.
