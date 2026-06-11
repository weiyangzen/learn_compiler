# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_schedule_messages.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_schedule_messages.cpp`
- Purpose: diagnostics for `schedule(...)` on `parallel for simd`.
- Important symbols: template `tmain<T,S,N,ST>` and `main` cover bad keywords, missing parens, illegal chunk with `runtime`, dependent/non-positive chunk sizes, duplicates, and template-instantiation error recovery.
- Configuration: `-verify` under both OpenMP modes.
- Dependencies/integration: exercises clause parser for schedule kinds/modifiers and chunk-size integer checks.
- Risks: parser recovery around malformed `schedule(kind, expr)` forms is brittle; keyword-set wording is part of the expected output.
- Study notes: shows distinction between valid schedule kinds and runtime restrictions, e.g. `runtime` must not take a chunk expression.
