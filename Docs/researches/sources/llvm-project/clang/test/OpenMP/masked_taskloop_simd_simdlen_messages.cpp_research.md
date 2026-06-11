# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_simdlen_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_simdlen_messages.cpp`
Purpose: same test shape as `safelen`, but for `simdlen(...)` on `masked taskloop simd`. It verifies syntax, constant-expression requirements, strictly positive values, duplicates, and recovery behavior.
Important symbols/configuration: same templated `tmain<T,S,N,ST>` structure, `foobool`, `S1`, and C++98/C++11 plus `-fopenmp`/`-fopenmp-simd` permutations. Cases mirror `safelen` to keep clause behavior aligned.
Dependencies/integration: depends on shared OpenMP clause parser/validator for SIMD length clauses and C++ constant-expression diagnostics. It also checks parser recovery on nested malformed `simdlen(simdlen(...`.
Risks/study notes: valuable as a regression pair with `safelen`; divergence between the two usually means clause-specific logic drift. Mostly text-brittle rather than algorithmically deep.
