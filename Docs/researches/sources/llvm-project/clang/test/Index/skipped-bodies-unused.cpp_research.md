# Research: sources/llvm-project/clang/test/Index/skipped-bodies-unused.cpp

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/skipped-bodies-unused.cpp`
Purpose: ensure body skipping suppresses body-only diagnostics like `-Wunused-parameter`. Local symbol `foo(int used, int unused)` writes only `used`; with full body analysis `unused` would warn, but `CHECK-NOT` requires silence. Integration role: validates diagnostic filtering under `CINDEXTEST_SKIP_FUNCTION_BODIES=1`.
