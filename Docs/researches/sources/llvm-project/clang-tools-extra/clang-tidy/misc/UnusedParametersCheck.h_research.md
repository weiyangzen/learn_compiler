# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UnusedParametersCheck.h

## Purpose
Declares the check for unused function parameters and associated fix-it generation.

## Important APIs/Data Structures
`UnusedParametersCheck` derives from `ClangTidyCheck`, overrides matcher registration, `check`, and option storage, and owns option booleans plus a lazily constructed `IndexerVisitor`.

## Control Flow
The implementation scans function definitions, then builds the index only when a warning path needs cross-reference information.

## Dependencies
Includes clang-tidy base APIs and uses `std::unique_ptr` for the private visitor.

## Integration Points
Registered as `misc-unused-parameters`.

## Risks
The incomplete visitor class requires an out-of-line destructor. Lazy indexing keeps cost down but means first warning triggers a full AST traversal.

## Test/Build Signals
Tests should verify option storage and destructor/linkage behavior.
