# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TaintTesterChecker.cpp

Source group: `group-004998-b6f4d288c8c0`
Grouped report: `Docs/researches/groups/group-004998-b6f4d288c8c0_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TaintTesterChecker.cpp`
- Purpose: testing-only checker that emits a report whenever an expression is tainted.
- Important symbols/configuration: `TaintTesterChecker`, `BT`, `checkPostStmt(const Expr *)`.
- Dependencies: `taint::isTainted`, `CheckerContext`, bug reporting.
- Integration role: simple harness for validating taint propagation behavior in tests.
- Risks: reports on every tainted expression post-visit, so it is intentionally noisy and unsuitable for production diagnostics.
- Study notes: there is no filtering or path refinement beyond `isTainted`.
