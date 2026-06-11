# Research: sources/llvm-project/clang/test/OpenMP/outlined_artificial.c

Source group: `group-005893-af1cf7b2df09`
Grouped report: `Docs/researches/groups/group-005893-af1cf7b2df09_research.md`

## `sources/llvm-project/clang/test/OpenMP/outlined_artificial.c`
- Purpose: Debug-info test ensuring OpenMP-generated outlined/helper functions are marked `DIFlagArtificial`, while user-authored functions are not.
- Important configuration: Requires `x86-registered-target`; compiles with `-debug-info-kind=constructor -fopenmp -emit-llvm` and checks debug metadata using FileCheck.
- Important symbols: User code includes `foo_simd(int,int)` with `#pragma omp ordered simd` and `main()` with `parallel`, `single`, and `taskloop`. FileCheck looks for `!DISubprogram` entries named `__captured_stmt_debug__`, `__captured_stmt`, `main.omp_outlined_debug__`, `.omp_task_entry.`, `.omp_outlined.`, and `main.omp_outlined`.
- Dependencies: Clang debug info emission, OpenMP outlining/task lowering, LLVM metadata printing.
- Integration role: Guards debugger-facing ABI/metadata quality for compiler-synthesized OpenMP helpers, especially outlined task and captured-statement functions.
- Risks: Metadata names are implementation-shaped and can shift with outlining strategy changes. This test checks flags, not source locations or full scope structure.
- Study notes: The contrast is explicit: `foo_simd` should keep normal `DIFlagPrototyped`, while every compiler-generated OpenMP helper should be artificial.
