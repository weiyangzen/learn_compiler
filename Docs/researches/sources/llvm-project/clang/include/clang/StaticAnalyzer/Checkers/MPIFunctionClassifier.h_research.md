# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/MPIFunctionClassifier.h

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/MPIFunctionClassifier.h`
- Purpose: Declares a classifier that recognizes MPI API names and groups them by semantic category for MPI-specific analysis.
- Important symbols/configuration: `MPIFunctionClassifier(ASTContext&)`, query methods like `isMPIType`, `isNonBlockingType`, `isPointToPointType`, collective subtype predicates (`isScatterType`, `isReduceType`, `isBcastType`), wait helpers (`isMPI_Wait`, `isWaitType`), and initialization helpers `identifierInit` / `init*Identifiers`.
- Dependencies: Uses `ASTContext` and `IdentifierInfo` via `CheckerContext.h`; relies on Clang identifier interning rather than string comparison at use sites.
- Integration role: Likely used by the MPI checker to cheaply classify calls once `IdentifierInfo*` is available from analyzed declarations/calls.
- Risks: Classification is string-list based and header-only declarations show fixed capacities in `SmallVector`; missing MPI API variants or future MPI additions would silently reduce coverage. The classifier distinguishes subfamilies, so incomplete initialization can misroute checker logic.
- Study notes: The dedicated `IdentifierInfo *IdentInfo_MPI_*` members suggest implementation compares pointer identity, not names, after one-time AST-context initialization.
