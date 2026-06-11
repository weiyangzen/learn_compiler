# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_schedule_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_schedule_messages.cpp`
Purpose: diagnostics for `schedule(...)` on `parallel for`.

Important symbols/configuration: `tmain<T,S,N,ST>` and `main` check accepted schedule kinds/modifiers (`static/dynamic/guided/auto/runtime/monotonic/nonmonotonic/simd`), malformed syntax, chunk-expression typing and positivity, duplicate clause rejection, invalid identifiers, and `default(none)` interaction when chunk expressions reference outer vars.

Dependencies/integration: exercises schedule-clause parser, chunk-expression semantics, and data-sharing analysis for expressions embedded in clause arguments.

Risks/study notes: chunk expressions can trigger both schedule diagnostics and `default(none)` sharing errors; this file is useful for seeing those combined paths.
