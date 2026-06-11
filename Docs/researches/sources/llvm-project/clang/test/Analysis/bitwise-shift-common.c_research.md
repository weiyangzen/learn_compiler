# Research: sources/llvm-project/clang/test/Analysis/bitwise-shift-common.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/bitwise-shift-common.c`
Purpose: defines default `core.BitwiseShift` checker behavior for negative/oversized right operands, state updates, tracked expressions, and permissive non-pedantic cases. Key symbols/config: many focused helpers, `clang_analyzer_value`, text-output notes, C and C++20 runs with/without `Pedantic=true`. Integration role: main non-pedantic spec for shift diagnostics and note quality. Risk/study note: one compound-range note is explicitly marked as suboptimal.
