# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/ForRangeCopyCheck.h

## Purpose
Declares the range-for copy performance check.

## Important APIs/Data Structures
The class stores `WarnOnAllAutoCopies` and `AllowedTypes`, and declares private helpers `handleConstValueCopy` and `handleCopyIsOnlyConstReferenced`.

## Control Flow
The header defines the check lifecycle and helper boundaries; implementation performs matcher setup and analysis.

## Dependencies
Depends on `ClangTidyCheck`.

## Integration Points
Integrated in the performance module with C++11 language support.

## Risks
Helper semantics depend on ASTContext and loop body availability, so declarations must stay aligned with implementation.

## Test/Build Signals
Build/test signals include option storage and C++11 gating.
