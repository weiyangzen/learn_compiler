# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_safelen_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_safelen_messages.cpp`
- Purpose: diagnostics for `safelen(...)`.
- Important symbols: `tmain<T,S,N,ST>`, `foobool`, `S1`, `main`.
- Configuration: default/C++98/C++11 under both OpenMP modes.
- Dependencies/integration: validates ICE requirement, strictly positive values, duplicate clause rejection, parser recovery, and malformed nested use.
- Risks: similar brittleness to `simdlen` and `collapse`; many lines intentionally combine parse and semantic failures.
- Study notes: `safelen` is treated as an ICE-only simd property, unlike ordinary expression-valued clauses such as `if` or `final`.
