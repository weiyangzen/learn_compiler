# Research: sources/llvm-project/clang/test/OpenMP/debug-info-complex-byval.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/debug-info-complex-byval.cpp`
Purpose: debug-info regression for `firstprivate` capture of C `_Complex float` into an outlined parallel region. Important symbols are function `a()`, local `float _Complex b`, and the split between `_Z1av.omp_outlined_debug__` and `_Z1av.omp_outlined`. Dependencies are OpenMP outlining, by-value coercion of complex types into `<2 x float>`/`i64`, and `#dbg_declare` emission under limited debug info. Integration role: ensures the outlined debug helper receives the complex value in a debuggable form while the non-debug outlined wrapper forwards the coerced payload correctly. Study note: this targets ABI/debug correspondence for non-scalar firstprivate values.
