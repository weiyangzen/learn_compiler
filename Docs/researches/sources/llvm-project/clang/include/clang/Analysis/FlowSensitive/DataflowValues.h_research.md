# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/DataflowValues.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/DataflowValues.h`
- Purpose: older generic container for per-edge, per-block, and optional per-statement dataflow values over a CFG.
- Important symbols/configuration: direction tags `forward_analysis_tag` and `backward_analysis_tag`; `DataflowValues<ValueTypes, DirTag>` stores `EdgeDataMap`, `BlockDataMap`, optional heap-allocated `StmtDataMap`, and `AnalysisData`.
- Dependencies/integration/risks/study notes: depends on legacy `ProgramPoint`/`CFG` infrastructure rather than the newer `Environment`-based framework; semantics of block/statement positions vary by analysis direction; manual `new`/`delete` of `StmtDataMap` is a legacy style worth noting.
