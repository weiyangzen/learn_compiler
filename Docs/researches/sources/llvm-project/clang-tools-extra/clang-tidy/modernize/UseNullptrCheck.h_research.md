# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseNullptrCheck.h

## Purpose
Declares the nullptr modernization check.

## Important APIs/Data Structures
Stores raw `NullMacrosStr`, split `SmallVector<StringRef, 1> NullMacros`, and `IgnoredTypes` as a vector of type-name patterns.

## Control Flow
The class is active for C++11 or C23, stores options, registers matchers, and processes cast-sequence matches.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-nullptr`. Option serialization keeps macro and ignored-type settings stable across config dumps.

## Risks
`StringRef` members point into option-backed storage; lifetime assumptions must remain valid. The header exposes C23 support in addition to C++11.

## Test/Build Signals
Build validates declarations. Tests should confirm option splitting/serialization and language gate behavior.
