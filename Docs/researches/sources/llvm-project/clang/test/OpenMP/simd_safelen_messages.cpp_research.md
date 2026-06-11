# Research: sources/llvm-project/clang/test/OpenMP/simd_safelen_messages.cpp

Source group: `group-005914-bcae4cbcef39`
Grouped report: `Docs/researches/groups/group-005914-bcae4cbcef39_research.md`

## `sources/llvm-project/clang/test/OpenMP/simd_safelen_messages.cpp`
- Purpose: parser and semantic diagnostics for the `safelen(...)` clause on `#pragma omp simd`.
- Important symbols: template `tmain<T, S, N, ST>` generates both valid and invalid constant-expression cases from template parameters; `foobool` and forward declaration `S1` are used to force non-ICE and non-value diagnostics.
- Dependencies/configuration: runs under both `-fopenmp` and `-fopenmp-simd`, with C++98 and C++11; the blanket `expected-note@* 0+{{declared here}}` supports repeated note matching from templated instantiations and constant-evaluation failures.
- Integration role: verifies clause parsing recovery, requirement for a parenthesized expression, strict positivity, ICE checking, duplicate `safelen` rejection, misuse of types instead of values, invalid non-integral expressions such as `argv[1]=2`, and diagnostic propagation through template instantiation. The malformed nested pragma near the end also checks recovery to the “must be a for loop” error.
- Risks: diagnostics depend on language-mode-specific constant-expression rules, so wording can differ between pre-C++11 and C++11; template-driven failures amplify brittleness.
- Study notes: this file is the safelen-specific counterpart to broader OpenMP parser tests and is useful for isolating how clause argument validation is implemented.
