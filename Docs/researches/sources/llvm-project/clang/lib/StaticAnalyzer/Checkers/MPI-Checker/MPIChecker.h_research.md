# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIChecker.h

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MPI-Checker/MPIChecker.h`
- Purpose: declares `MPIChecker`, the checker entry point for MPI API usage verification.
- Important symbols: checker inherits `Checker<check::PreCall, check::DeadSymbols>`; inline `checkPreCall` performs lazy `dynamicInit` then runs unmatched-wait and double-nonblocking checks; inline `checkDeadSymbols` drives missing-wait detection; private helpers gather request regions for wait operations.
- Dependencies: `MPIBugReporter.h`, `MPITypes.h`, `MPIFunctionClassifier.h`, and path-sensitive analyzer call/context headers.
- Integration role: defines the checker’s public callback surface and owns long-lived per-translation-unit helpers: `FuncClassifier` and `BReporter`.
- Risks: lazy initialization uses `const_cast` on a `const std::unique_ptr<MPIFunctionClassifier>` member, which is deliberate but non-idiomatic; ordering in `checkPreCall` matters because wait handling runs before nonblocking handling.
- Study notes: constructor initializes `BReporter(*this)`, tying bug types to the checker instance; the classifier is created from `ASTContext`, so function name tables are context-bound rather than global.
