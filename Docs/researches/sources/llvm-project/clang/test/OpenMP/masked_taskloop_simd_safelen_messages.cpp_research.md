# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_safelen_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_safelen_messages.cpp`
Purpose: clause-specific diagnostics for `safelen(...)` on `masked taskloop simd`. It checks parsing, integral-constant-expression enforcement, positivity, duplicates, and malformed non-loop follow-ups.
Important symbols/configuration: templated `tmain<T,S,N,ST>`, `foobool`, forward-declared `S1`, and C++98/C++11 run matrix under both `-fopenmp` and `-fopenmp-simd`. Template parameters intentionally create dependent and negative values (`N`, `ST`) to test constant evaluation and strict positivity.
Dependencies/integration: exercises OpenMP clause parsing plus C++ constant-expression machinery, with language-version differences in diagnostics for invalid expression types. It also checks that a malformed pragma still enforces “statement must be a for loop”.
Risks/study notes: diagnostic differences between C++98 and C++11 are intentional, so refactors around constexpr evaluation can break expected text. This is a compact reference for simd-lane safety clause validation.
