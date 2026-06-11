# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/Z3CrosscheckVisitor.h

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/Z3CrosscheckVisitor.h`
- Purpose: Declares a bug-report visitor and oracle used to refute candidate reports with Z3 by replaying path constraints.
- Important symbols/configuration: `Z3CrosscheckVisitor`, nested `Z3Result { IsSAT, Z3QueryTimeMilliseconds, UsedRLimit }`, `addConstraints`, `ConstraintMap Constraints`, `finalizeVisitor`; `Z3CrosscheckOracle` with `Z3Decision { AcceptReport, RejectReport, RejectEQClass }` and `interpretQueryResult`.
- Dependencies: Builds on `BugReporterVisitors.h` and `AnalyzerOptions`; uses `ConstraintMap` from ranged constraint infrastructure.
- Integration role: Attached during bug-report generation when crosschecking is enabled. Visitor collects constraints along a path; oracle applies time/rlimit heuristics across an equivalence class to accept, reject, or abandon further crosschecks.
- Risks: Heuristic thresholds are configuration-sensitive and can reject an entire equivalence class for budget reasons, not just logical unsat. The design couples solver result quality with performance accounting.
- Study notes: The visitor and oracle are separate on purpose: one gathers per-report evidence, the other manages eq-class-level policy.
