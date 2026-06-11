# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIBugReporter.h

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIBugReporter.h`
- Purpose: declares the MPI bug-reporting helper and its nested path visitor.
- Important symbols: three `BugType` instances categorized under `"MPI Error"`; `RequestNodeVisitor` stores `RequestRegion`, `ErrorText`, and a one-shot `IsNodeFound` flag, with `Profile` keyed by the region.
- Dependencies: `MPITypes.h` for `Request`/`RequestMap`, Static Analyzer `BugType`/visitor APIs, and LLVM string support.
- Integration role: provides a stable reporting interface so `MPIChecker` can stay focused on state transitions rather than report assembly.
- Risks: the interface passes `const Request &Req` to report functions but visible implementation does not use it, so caller/reporting contracts are looser than they appear.
- Study notes: constructor requires a `CheckerBase` reference because `BugType` ownership is tied to the checker instance.
