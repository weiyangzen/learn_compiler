# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_simdlen_messages.cpp

Source group: `group-005936-897e184d3fe7`
Grouped report: `Docs/researches/groups/group-005936-897e184d3fe7_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_simdlen_messages.cpp`
- Purpose: negative coverage for `simdlen(...)` on `target parallel for simd`, including its interaction with `safelen(...)`.
- Important symbols/config: same template-driven structure as the `safelen` test; explicit good cases for `simdlen(2), safelen(4)` and `simdlen(4), safelen(4)`, plus a bad ordering/constraint case for `simdlen(8), safelen(4)`.
- Dependencies: parser recovery, ICE evaluation, positive-integer validation, duplicate `simdlen` rejection, and cross-clause semantic enforcement (`simdlen <= safelen`).
- Integration role: guards the semantic rule that `simdlen` must not exceed `safelen`, while also covering malformed tokens, non-values, non-integral expressions, and pragma-followed-by-non-loop failures.
- Risks/study notes: this is partly a policy test for clause interaction, not just parsing; changing when or where the `simdlen`/`safelen` relation is diagnosed will likely require synchronized updates to both template and `main` cases.
