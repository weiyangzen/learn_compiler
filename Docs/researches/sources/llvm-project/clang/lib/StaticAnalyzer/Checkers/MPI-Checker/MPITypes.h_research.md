# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPITypes.h

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPITypes.h`
- Purpose: defines the analyzer model types for MPI request tracking.
- Important symbols: `Request` wraps a small state enum `Nonblocking`/`Wait`, implements `Profile` and equality for persistent program-state storage; `RequestMap` is a tag type; `RequestMapImpl` is an `ImmutableMap<const MemRegion *, Request>`; `ProgramStateTrait<mpi::RequestMap>` installs the map into analyzer state.
- Dependencies: `MPIFunctionClassifier.h` and analyzer call-event headers are included, though this file’s visible logic mainly depends on `MemRegion`, `ImmutableMap`, and `FoldingSetNodeID`.
- Integration role: this header is the shared contract between `MPIChecker` and `MPIBugReporter` for representing request lifecycle in program state.
- Risks: the model is intentionally minimal and cannot encode richer MPI states such as completed/tested/cancelled requests without API changes.
- Study notes: keys are memory regions, not symbols, so the checker tracks request storage locations rather than abstract request identities.
