# Research: sources/llvm-project/clang/test/Analysis/diagnostics/invalid-srcloc-fix.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/invalid-srcloc-fix.cpp`
Regression for invalid source locations in plist/report-stmts output. The conversion-expression `return h();` previously triggered bad locations; now it should just produce a stable statement warning.
