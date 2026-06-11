# Research: sources/llvm-project/clang/test/OpenMP/openmp_common.c

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/openmp_common.c`
- Purpose: baseline parser diagnostics for incomplete or unknown `#pragma omp` directives.
- Key configuration: `-fopenmp` and `-fopenmp-simd`.
- Important symbols: bare `#pragma omp`, `#pragma omp unknown_directive`, and an illegal pragma placed inside a `struct` definition.
- Dependencies/integration: generic parser coverage across file scope, function scope, and declaration context.
- Risks/study notes: the struct member case shows OpenMP directives are statement-level, not declaration-member annotations here.
