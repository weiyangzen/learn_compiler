# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_final_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_final_messages.cpp`
- Purpose: diagnostics coverage for the `final(...)` clause on this composite taskloop directive.
- Important symbols: `tmain<T,S>`, `foobool`, `S1`, and local `z` variables to force parsing/type cases.
- Configuration: `-verify`, `-ferror-limit 100`, both OpenMP modes.
- Dependencies/integration: checks clause parsing, duplicate `final` rejection, invalid type-name use, parser recovery on malformed expressions, and acceptance of ordinary scalar expressions.
- Risks: mostly parser-recovery brittle; several lines intentionally provoke multiple diagnostics from one malformed clause.
- Study notes: unlike `collapse`/`simdlen`, `final` is expression-based rather than ICE-restricted in these tests.
