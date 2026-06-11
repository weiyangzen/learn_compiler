# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_safelen_messages.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_safelen_messages.cpp`
- Purpose: negative parser/semantic test for `#pragma omp master taskloop simd safelen(...)` under `-fopenmp` and `-fopenmp-simd`, across default/C++98/C++11 modes.
- Important symbols/config: `tmain<T,S,N,ST>` centralizes template-dependent cases; `foobool`, forward-declared `S1`, and `argv[1]=2` trigger non-ICE, type, and syntax failures. `expected-error/-warning/-note` annotations define exact diagnostics, including duplicate `safelen`, missing parens, nonpositive values, and non-value names.
- Dependencies/integration/risk: depends on Clang `-verify` harness and OpenMP front-end diagnostics for `master taskloop simd`. Good study case for clause parsing vs constant-expression validation vs template-instantiation notes; fragile if wording or note locations change.
