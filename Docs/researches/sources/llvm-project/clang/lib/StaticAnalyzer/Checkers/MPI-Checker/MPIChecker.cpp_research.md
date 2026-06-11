# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIChecker.cpp

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIChecker.cpp`
- Purpose: implements the MPI path-sensitive state machine that tracks `MPI_Request`-like memory regions across nonblocking calls and waits.
- Important symbols: `checkDoubleNonblocking` records `Request::State::Nonblocking` and reports reuse without an intervening wait; `checkUnmatchedWaits` marks regions as `Wait` and reports waits with no prior tracked nonblocking op; `checkMissingWaits` emits when a tracked nonblocking request region dies still unresolved; `topRegionUsedByWait` and `allRegionsUsedByWait` distinguish `MPI_Wait` vs `MPI_Waitall`.
- Dependencies: `MPIChecker.h`, `MPIFunctionClassifier`, analyzer dynamic-extent support via `getDynamicElementCount`, memory-region APIs (`ElementRegion`, `TypedRegion`), and program state `RequestMap`.
- Integration role: this is the main execution logic behind the MPI checker, invoked from `PreCall` and `DeadSymbols` hooks declared in the header and registered at file end.
- Risks: `MPI_Waitall` reasoning assumes a concrete dynamic element count and casts directly to `nonloc::ConcreteInt`, so symbolic or unknown extents may be fragile; only typed regions are tracked, which intentionally drops some cases; state is keyed by memory region identity, so alias-heavy request handling may reduce precision.
- Study notes: both error and non-error paths still update state; unmatched waits and missing waits share the same map cleanup flow, which keeps stale request entries from persisting.
