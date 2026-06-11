# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIBugReporter.cpp

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIBugReporter.cpp`
- Purpose: contains prebuilt MPI-specific diagnostic emitters for request-state misuse found by the path-sensitive MPI checker.
- Important symbols: `reportDoubleNonblocking`, `reportMissingWait`, `reportUnmatchedWait`; nested `RequestNodeVisitor::VisitNode` finds the earlier state transition where a request first became relevant and adds a path note.
- Dependencies: `MPIBugReporter.h`, analyzer bug reporting classes, `CallEvent`, `MemRegion`, and the `RequestMap` program state defined elsewhere.
- Integration role: this is the reporting layer used by `MPIChecker`; it converts abstract request-state failures into human-readable `PathSensitiveBugReport`s with source ranges and explanatory path pieces.
- Risks: `VisitNode` assumes `N->getFirstPred()` exists and that the request is still tracked at report time; the text is concise but state-model-specific, so any future request-state expansion must keep visitor logic synchronized.
- Study notes: diagnostics mark the request region interesting, which helps path pruning and report focus; only double-nonblocking and missing-wait reports attach the custom visitor.
