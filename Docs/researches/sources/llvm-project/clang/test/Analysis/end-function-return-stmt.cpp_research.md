# Research: sources/llvm-project/clang/test/Analysis/end-function-return-stmt.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/end-function-return-stmt.cpp`
- Purpose: tests `debug.AnalysisOrder:EndFunction` metadata about whether an end-of-function `ReturnStmt` is recoverable.
- Important symbols: `noReturnStmt`, `dtorAfterReturnStmt`, `endsWithReturnStmt`, and destructor-bearing `S`.
- Integration/risk notes: distinguishes ordinary trailing `CFGStmt` from `CFGAutomaticObjDtor` endings; this is about end-of-function bookkeeping, not diagnostics.
