# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_thread_limit_messages.cpp

Source group: `group-006007-1ad4271c0c2a`
Grouped report: `Docs/researches/groups/group-006007-1ad4271c0c2a_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_thread_limit_messages.cpp`
- Purpose: parser/semantic test for `thread_limit(...)` on `teams distribute parallel for simd`.
- Important symbols: template `tmain<T,C>` checks acceptance of integral NTTP `C` and rejection of type name `T`; locals `a`, `z`, and ternary expressions probe type checking and positivity.
- Configuration/dependencies: C++11-only in both `-fopenmp` and `-fopenmp-simd`; uses `-verify` comments only.
- Integration role: verifies that this combined directive accepts one `thread_limit` clause, requires integral/unscoped-enum expressions, rejects non-positive values, and emits “extra tokens ignored” on malformed trailing `)`.
- Risks: uses unsigned wraparound example `-10u` as accepted input, which is intentional but subtle and could confuse future maintainers.
- Study notes: this file differs from the non-simd sibling mainly in directive spelling and exact warning text naming `teams distribute parallel for simd`.
