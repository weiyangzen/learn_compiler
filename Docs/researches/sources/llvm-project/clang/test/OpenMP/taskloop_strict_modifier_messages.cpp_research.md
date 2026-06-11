# Research: sources/llvm-project/clang/test/OpenMP/taskloop_strict_modifier_messages.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_strict_modifier_messages.cpp`
- Purpose: diagnostic coverage for malformed `strict` modifiers in `grainsize(...)` and `num_tasks(...)`, with behavior split between OpenMP 5.1 and 5.0.
- Important symbols/config: `tmain<T,S>` plus `main` repeat the same malformed shapes across `taskloop`, `masked/master` combinations, and `... simd`; cases distinguish missing `:`, unknown modifier names like `aa`, and 5.0 fallback where `strict` is parsed as an undeclared identifier.
- Integration/risk/study notes: version-tagged expectations (`omp51`, `omp50`) are the key dependency; this file is broad but repetitive, so its value is in proving consistency of diagnostics across all combined-directive spellings.
