# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/EnumSizeCheck.h

## Purpose
Declares the enum-size performance check.

## Important APIs/Data Structures
The class stores `EnumIgnoreList` and overrides matcher registration, diagnostics, option storage, and language support.

## Control Flow
Implementation controls range computation and diagnostics; header defines the clang-tidy interface.

## Dependencies
Depends on `ClangTidyCheck` and `<vector>`.

## Integration Points
Integrated in the performance module and gated to C++11.

## Risks
Ignore-list regex behavior is fixed at construction, so option parsing must be complete before matcher registration.

## Test/Build Signals
Build/test signals include option serialization and C++11 language gate.
