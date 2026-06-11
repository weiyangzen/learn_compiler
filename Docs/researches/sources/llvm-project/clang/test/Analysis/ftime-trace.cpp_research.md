# Research: sources/llvm-project/clang/test/Analysis/ftime-trace.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/ftime-trace.cpp`
- Purpose: broader `-ftime-trace` coverage for per-function, report-flush, work-item, checker-hook, and checker-callback timing records.
- Important symbols: `f`, division-by-zero report, multiple `CHECK` prefixes on trace JSON.
- Integration/risk notes: guards analyzer performance-report schema and naming conventions.
