# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/FunctionSummary.cpp

Source group: `group-005003-62a91300f088`
Grouped report: `Docs/researches/groups/group-005003-62a91300f088_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/FunctionSummary.cpp`
- Purpose: trivial aggregation helpers for `FunctionSummariesTy`.
- Important symbols/config:
  - `getTotalNumBasicBlocks()` sums `TotalBasicBlocks`.
  - `getTotalNumVisitedBasicBlocks()` sums `VisitedBasicBlocks.count()`.
- Dependencies:
  - `FunctionSummary.h` data layout; no external analyzer logic here.
- Integration role:
  - Supports reporting/statistics across per-function summaries maintained elsewhere, likely for coverage/perf diagnostics.
- Risks:
  - None in isolation; correctness depends entirely on upstream summary population.
- Study notes:
  - This file is a thin implementation stub, useful only as confirmation that summary totals are aggregated lazily from the internal `Map`.
