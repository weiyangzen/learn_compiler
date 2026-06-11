# Research: sources/llvm-project/clang/test/OpenMP/ompx_bare_messages.c

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/ompx_bare_messages.c`
- Purpose: validates placement rules and required companion clauses for the OpenMP extension clause `ompx_bare`.
- Key configuration: tested under `-fopenmp`, `-fopenmp-simd`, and with a target triple including `-fopenmp-targets=nvptx64`.
- Important symbols: `bar()` places `ompx_bare` on invalid directives and once on `#pragma omp target teams` without required `num_teams`/`thread_limit`.
- Dependencies/integration: purely parser/Sema coverage for an extension clause with directive-specific gating.
- Risks/study notes: expected notes are part of the UX contract, explicitly telling users the only valid directive form.
