# Research: sources/llvm-project/clang/test/OpenMP/linking.c

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/linking.c`
- Purpose: driver test for linker arguments produced by `-fopenmp`, `-fopenmp=libgomp/libomp/libiomp5`, and `-fopenmp-simd`.
- Important symbols/config: `-###` checks only driver command lines; Linux cases expect `-l<default OpenMP lib>` or `-lgomp -lrt`, MSVC cases expect `link.exe`, `-nodefaultlib:vcomp*`, `-libpath`, and correct `-defaultlib`; `-fopenmp-simd` must not link any OpenMP runtime.
- Integration/risk/study notes: depends on target triple selection and driver logic rather than codegen; strong coverage for runtime selection/override behavior, but comments note `DEFAULT_OPENMP_LIB` still reflects configure-time substitution expectations.
