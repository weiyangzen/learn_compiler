# Research: sources/llvm-project/clang/test/OpenMP/target_simd_simdlen_messages.cpp

Source group: `group-005942-9f88d4a4b4fb`
Grouped report: `Docs/researches/groups/group-005942-9f88d4a4b4fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_simdlen_messages.cpp`
Purpose: companion diagnostic test for `target simd simdlen(...)`, including the extra semantic relation between `simdlen` and `safelen`.

Important symbols/configuration:
- Same run matrix style as `safelen` test.
- Template `tmain<T,S,N,ST>` reuses the same dependence-pattern loop body.
- Positive checks:
  - `simdlen(4)`
  - `simdlen(2), safelen(4)`
  - `simdlen(4), safelen(4)`
- Distinct semantic check:
  - `simdlen(8), safelen(4)` must diagnose `simdlen <= safelen`.

Dependencies/integration role:
- Covers parser recovery, ICE validation, positivity checks, duplicate clause rejection, and cross-clause semantic validation in Clang’s OpenMP handling.
- Mirrors the `safelen` suite, making it useful for comparing the two clause implementations.

Risks:
- Same fragility around parser recovery and standard-specific constant-expression diagnostics.
- The explicit `simdlen`/`safelen` ordering rule means changes in clause validation order can affect expected output.

Study notes:
- `simdlen` has the same “strictly positive ICE” requirement as `safelen`.
- This file is the visible source proving Clang checks the pairwise constraint `simdlen <= safelen` for `target simd`.
