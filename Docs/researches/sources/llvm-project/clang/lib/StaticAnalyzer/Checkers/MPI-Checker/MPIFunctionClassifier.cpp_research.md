# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIFunctionClassifier.cpp

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIFunctionClassifier.cpp`
- Purpose: populates and queries MPI function-classification tables used by the checker to recognize MPI calls and subcategories.
- Important symbols: `identifierInit` delegates to `initPointToPointIdentifiers`, `initCollectiveIdentifiers`, and `initAdditionalIdentifiers`; vectors such as `MPIType`, `MPINonBlockingTypes`, `MPICollectiveTypes`, `MPICollToCollTypes`, etc. store `IdentifierInfo *`; query methods like `isNonBlockingType`, `isWaitType`, `isGatherType`, `isBcastType` are simple membership tests.
- Dependencies: the unseen header `MPIFunctionClassifier.h`, `ASTContext` identifier interning, and `llvm::is_contained`.
- Integration role: centralizes string-to-classification setup so the checker proper can remain identifier-driven instead of hard-coding names inline.
- Risks: coverage is explicit and finite, so unsupported MPI routines are invisible to the checker; initialization repeats many push-backs manually, which is easy to drift when APIs evolve.
- Study notes: `MPI_Wait` and `MPI_Waitall` are classified only in “additional identifiers”; several helpers distinguish semantic subfamilies beyond what current request-tracking visibly uses.
