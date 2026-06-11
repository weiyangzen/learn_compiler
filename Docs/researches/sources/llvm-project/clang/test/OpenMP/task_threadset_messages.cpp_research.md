# Research: sources/llvm-project/clang/test/OpenMP/task_threadset_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_threadset_messages.cpp`
- Purpose: versioned diagnostic coverage for the OpenMP 6.0 `threadset(...)` clause on `task` and `taskloop`.
- Important configuration: `OMP60` enables positive/negative 6.0 tests; older versions assert `unexpected OpenMP clause` errors; duplicated for `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: `ComplexStruct`, templated `TemplateClass<T>`, valid enumerants `omp_pool` and `omp_team`, and invalid-argument forms.
- Integration role: verifies parser acceptance, allowed enumerants, and version gating for new 6.0 task/threadset syntax.
- Risks/study notes: primarily a parser/feature-gating test; useful when auditing how new OpenMP 6 clauses are introduced with old-version rejection.
