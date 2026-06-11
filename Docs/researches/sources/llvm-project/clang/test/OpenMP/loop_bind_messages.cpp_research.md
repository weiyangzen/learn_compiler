# Research: sources/llvm-project/clang/test/OpenMP/loop_bind_messages.cpp

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/loop_bind_messages.cpp`
- Purpose: semantic diagnostics test for valid and invalid `omp loop` binding/nesting.
- Important symbols/config: expected-error annotations cover missing `bind` on orphan loops, illegal close nesting inside `parallel for`, `for`, `sections`, `target teams distribute parallel for`, `teams loop`, and illegal `reduction` on `bind(teams)`.
- Integration/risk/study notes: this file documents the user-facing rule set more clearly than the codegen tests; good study target for OpenMP `loop` binding constraints and error wording stability.
