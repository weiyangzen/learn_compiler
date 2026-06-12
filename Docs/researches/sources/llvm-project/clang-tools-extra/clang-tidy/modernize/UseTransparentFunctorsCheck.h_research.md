# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseTransparentFunctorsCheck.h

## Purpose
Declares the `UseTransparentFunctorsCheck` C++14 modernization check.

## Important APIs/Data Structures
The class stores the immutable `SafeMode` option and overrides matcher registration, diagnostics, option storage, and language support.

## Control Flow
Control flow is provided by clang-tidy callbacks implemented in the `.cpp`.

## Dependencies
Depends on `ClangTidyCheck`.

## Integration Points
Integrated with the `SafeMode` option and C++14 language gate.

## Risks
Because safe mode changes matcher registration, option construction must happen before matchers are registered.

## Test/Build Signals
Build/test signals include option serialization and language gating.
