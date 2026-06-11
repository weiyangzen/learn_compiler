# Research: sources/llvm-project/clang/test/OpenMP/ordered_doacross_codegen.c

Source group: `group-005893-af1cf7b2df09`
Grouped report: `Docs/researches/groups/group-005893-af1cf7b2df09_research.md`

## `sources/llvm-project/clang/test/OpenMP/ordered_doacross_codegen.c`
- Purpose: C codegen test for `#pragma omp for ordered(1)` with doacross dependencies, validating both legacy `depend(...)` syntax and OpenMP 5.2 `doacross(...)` spelling.
- Important configuration: `RUN` lines cover normal OpenMP lowering, `-fopenmp-enable-irbuilder`, PCH reuse, OpenMP 5.2 via `-fopenmp-version=52 -DOMP52`, and `-fopenmp-simd` negative checks (`SIMD-ONLY0-NOT: {{__kmpc|__tgt}}`).
- Important symbols: `extern int n;`, global arrays `a/b/c/d`, `foo()`, and `main()`. FileCheck anchors on `[[KMP_DIM]]`, `[[DIMS]]`, `[[GTID]]`, and runtime calls such as `__kmpc_doacross_init/post/wait/fini`.
- Dependencies: Clang cc1 OpenMP codegen, LLVM IR patterns, FileCheck, and the libomp ABI (`__kmpc_*` entry points).
- Integration role: Exercises how Clang lowers ordered-doacross metadata into runtime dimension descriptors and per-iteration counters for 1-D loops.
- Risks: Very pattern-sensitive; small IR reshaping, GTID acquisition timing, or expression canonicalization can break checks. Coverage is narrow to 1-D integer loops and specific sink distances.
- Study notes: The key behavior is the conversion from loop iteration `i` into a doacross counter array, then emitting `post` for sources and `wait` for sinks. The IRBuilder path deliberately re-fetches GTID before `post/wait`, unlike the normal path.
