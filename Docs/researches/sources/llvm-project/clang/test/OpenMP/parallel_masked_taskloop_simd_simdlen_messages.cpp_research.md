# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_simdlen_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_simdlen_messages.cpp`
- Purpose: diagnostics for `simdlen(...)`.
- Important symbols: same pattern as `safelen`: `tmain<T,S,N,ST>`, `foobool`, `S1`, `main`.
- Configuration: default/C++98/C++11, both OpenMP modes.
- Dependencies/integration: checks ICE parsing, positivity, duplicate-clause rejection, and statement-shape recovery after malformed directives.
- Risks: formatting and recovery sensitive; near-parallel to `safelen`, so rule drift between the two would likely show up here.
- Study notes: this file pairs with `safelen` to pin down the simd-width metadata clauses accepted on this composite directive.
