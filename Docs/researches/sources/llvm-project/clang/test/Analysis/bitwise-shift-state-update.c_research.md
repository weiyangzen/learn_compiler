# Research: sources/llvm-project/clang/test/Analysis/bitwise-shift-state-update.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/bitwise-shift-state-update.c`
Purpose: isolates constraint-state refinement produced by the BitwiseShift checker. Key symbols/config: `clang_analyzer_value`, `state_update_generic`, `state_update_exact_shift`, pedantic mode plus `debug.ExprInspection`, `eagerly-assume=false`. Integration role: verifies the checker feeds narrowed ranges (`left >= 0`, `0 <= right < 32`, etc.) back into the engine. Risk/study note: C and C++ differ on max exact shift range, which is encoded here.
