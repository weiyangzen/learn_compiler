# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopAccessAnalysisPrinter.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/LoopAccessAnalysisPrinter.h`
Purpose: declares printer for loop-access analysis results. Key symbols: `LoopAccessInfoPrinterPass(raw_ostream&, bool AllowPartial)`, stored `OS` and `AllowPartial`, `run(Function&, ...)`. Dependencies: function PM plus loop-analysis reporting. Integration: analysis inspection tool rather than transform. Risks/study notes: `AllowPartial` affects report completeness/policy.
