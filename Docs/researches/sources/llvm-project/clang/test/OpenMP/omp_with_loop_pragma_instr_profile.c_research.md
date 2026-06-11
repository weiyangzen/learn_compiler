# Research: sources/llvm-project/clang/test/OpenMP/omp_with_loop_pragma_instr_profile.c

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/omp_with_loop_pragma_instr_profile.c`
- Purpose: verifies profile instrumentation is injected into outlined OpenMP regions that also carry loop pragmas.
- Key configuration: `-fprofile-instrument=clang` plus OpenMP codegen.
- Important symbols: `sub.omp_outlined` and repeated `@llvm.instrprof.increment` checks across entry and internal CFG blocks.
- Dependencies/integration: tests interaction between OpenMP outlining and frontend instrumentation passes.
- Risks/study notes: block-name checks are CFG-shape-sensitive; failures here often indicate outline CFG restructuring rather than profiling bugs alone.
