# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UniqueptrResetReleaseCheck.h

## Purpose
Declares the check replacing `unique_ptr::reset(release())` with assignment or move assignment.

## Important APIs/Data Structures
`UniqueptrResetReleaseCheck` derives from `ClangTidyCheck`, gates to C++11, overrides PP callback registration, matcher registration, `check`, and option storage, and owns a `utils::IncludeInserter`.

## Control Flow
The implementation records include state before matching and uses the inserter during diagnostics when `<utility>` is required.

## Dependencies
Includes clang-tidy base APIs and `IncludeInserter`.

## Integration Points
Registered as `misc-uniqueptr-reset-release`; participates in clang-tidy include insertion infrastructure.

## Risks
The include inserter must be registered with the preprocessor before fix-its are generated.

## Test/Build Signals
Tests should verify C++11 gating and include insertion option storage.
