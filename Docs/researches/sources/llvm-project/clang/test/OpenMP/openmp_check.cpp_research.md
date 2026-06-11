# Research: sources/llvm-project/clang/test/OpenMP/openmp_check.cpp

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/openmp_check.cpp`
- Purpose: rejects malformed nested directive expansion produced through `_Pragma`.
- Key configuration: tested across default, C++98, C++11, and `-fopenmp-simd`.
- Important symbols: macro `p` expands to `_Pragma("omp parallel")`; `#pragma omp parallel p` should diagnose “unexpected OpenMP directive”.
- Dependencies/integration: covers pragma lexing/parsing interaction with macro-expanded pragmas and nested constructs inside lambdas.
- Risks/study notes: also ensures normal nested target inside lambda still parses, so the failure is specifically about directive stacking.
