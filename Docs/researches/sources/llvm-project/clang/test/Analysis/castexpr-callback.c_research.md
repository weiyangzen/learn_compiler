# Research: sources/llvm-project/clang/test/Analysis/castexpr-callback.c

Source group: `group-005037-9ce4c615527d`
Grouped report: `Docs/researches/groups/group-005037-9ce4c615527d_research.md`

## `sources/llvm-project/clang/test/Analysis/castexpr-callback.c`
Purpose: checks callback ordering from `debug.AnalysisOrder` around `CastExpr`. Important config enables `PreStmtCastExpr` and `PostStmtCastExpr`, and `FileCheck` expects both `LValueToRValue` and `IntegralCast` callbacks in order for `(int)c`. Integration role: guards analyzer traversal/event sequencing. Risks/study notes: extremely small but sensitive to CFG/visitor ordering changes.
