# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_nowait_messages.cpp

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_nowait_messages.cpp`
Purpose: versioned diagnostics for `nowait` on `target parallel for`, especially the grammar change between OpenMP 5.2-and-earlier and 6.0 parsing.

Important symbols/configuration: `main` feeds malformed `nowait(...)` spellings, combined with `device(-10u)` and arbitrary expressions, under expectation groups `omp-52-and-earlier` and `omp-60-and-later`. The undeclared `S1` use distinguishes “ignored trailing tokens” from real clause parsing.

Dependencies/integration role: triple is fixed to macOS x86_64 but the test is front-end only. It verifies how the parser treats `nowait` as bare modifier-like syntax in older modes versus stricter clause parsing later.

Risks/study notes: this file is almost entirely about parser mode selection, not semantics. Any change to OpenMP 6.0 `nowait` grammar or diagnostic recovery will likely require updating many expectations here.
