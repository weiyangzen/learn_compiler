# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_simdlen_messages.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_simdlen_messages.cpp`
- Purpose: parser/sema diagnostics for `simdlen(...)`.
- Important symbols: same pattern as safelen/collapse tests via template `tmain<T,S,N,ST>` and `main`, covering malformed syntax, non-ICE values, non-positive values, duplicates, and dependent template arguments.
- Configuration: default/C++98/C++11 and both OpenMP modes.
- Dependencies/integration: tests constant-expression validation and clause parser handling for requested SIMD width.
- Risks: similar to `safelen` test: mostly recovery- and wording-sensitive rather than semantically deep.
- Study notes: pairs naturally with `safelen_messages.cpp`; together they define numeric clause acceptance, while cross-clause ordering/compatibility is tested elsewhere.
