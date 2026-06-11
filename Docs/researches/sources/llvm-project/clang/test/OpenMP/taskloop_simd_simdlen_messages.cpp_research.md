# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_simdlen_messages.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_simdlen_messages.cpp`
- Purpose: negative parser/semantic coverage for `#pragma omp taskloop simd simdlen(...)` under `-fopenmp` and `-fopenmp-simd`, across default, C++98, and C++11 modes.
- Important symbols/config: `foo()`, `foobool(int)`, forward-declared `S1`, and template `tmain<T,S,N,ST>` generate dependent and non-dependent clause arguments; the test exercises missing parentheses, empty expressions, non-ICE values, non-positive values, duplicate `simdlen`, type names used as values, and extra-token handling.
- Integration/risk/study notes: this is tightly coupled to Clang diagnostic text and note counts, including dialect-specific constant-expression wording around `argv[1]=2`; study it as a map of `simdlen` validation rules for taskloop-simd parsing and template-instantiation error propagation.
