# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_schedule_messages.cpp

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_schedule_messages.cpp`
Purpose: parse and semantic validation for `schedule(...)` on `target parallel for`.

Important symbols/configuration: `tmain<T, S, N, ST>` and `main` cover missing parens, invalid schedule kinds, malformed chunk syntax, duplicate clauses, positivity checks for chunk sizes, non-values (`S`, `S1`), wrong types (`argv[1]=2`), and template-dependent chunk expressions. Valid cases include `guided`, `dynamic`, `static`, `auto`, and expressions like `1 + z`.

Dependencies/integration role: front-end-only test under `-verify` for both OpenMP modes. It targets schedule-clause parsing plus semantic checks on chunk expressions.

Risks/study notes: parser recovery is intentionally stressed; some directives produce both schedule-kind diagnostics and generic missing-`)` diagnostics. The template cases are useful for tracing when a dependent expression becomes a nonpositive chunk after instantiation.
