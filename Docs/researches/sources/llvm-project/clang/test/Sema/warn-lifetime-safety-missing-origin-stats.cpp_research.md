# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety-missing-origin-stats.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-missing-origin-stats.cpp`
- Purpose: smoke test that `-print-stats -Wlifetime-safety` emits the lifetime-safety missing-origin statistic headers.
- Important symbols/config: only `CHECK` lines for “Missing Origin per QualType” and “per StmtClassName”.
- Dependencies/integration: stats-printing path rather than normal diagnostics.
- Risks/study notes: intentionally minimal; it guards reporting infrastructure existence, not analysis correctness.
