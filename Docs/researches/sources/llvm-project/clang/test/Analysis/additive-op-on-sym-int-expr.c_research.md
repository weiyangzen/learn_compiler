# Research: sources/llvm-project/clang/test/Analysis/additive-op-on-sym-int-expr.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/additive-op-on-sym-int-expr.c`
Purpose: checks normalization of symbolic `sym +/- const` expressions across casts, signed/unsigned conversions, min-value edge cases, and a crash reproducer. Key symbols/config: `clang_analyzer_dump`, `clang_analyzer_dumpL`, `intMin`, `longMin`, `testInspect`, `testMin`, conversion helpers, `crashTest`; runs with `core,apiModeling,debug.ExprInspection` on `x86_64-unknown-linux-gnu`. Integration role: ensures expression-printing/canonicalization feeds later analysis in stable form. Risk/study note: some cases intentionally preserve non-normalized forms when negation would be unrepresentable.
