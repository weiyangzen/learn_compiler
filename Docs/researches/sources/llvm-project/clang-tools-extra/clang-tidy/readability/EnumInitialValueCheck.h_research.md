# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/EnumInitialValueCheck.h

## Purpose
Declares the readability check that enforces consistent explicit initialization style for enum enumerators.

## Important APIs/Data Structures
`EnumInitialValueCheck` derives from `ClangTidyCheck` and overrides option storage, matcher registration, and check handling. It stores two option-backed booleans: `AllowExplicitZeroFirstInitialValue` and `AllowExplicitSequentialInitialValues`.

## Control Flow
The constructor initializes options. Clang-tidy calls `registerMatchers` to bind enum declarations and `check` to emit diagnostics and fix-its. Traversal is `TK_IgnoreUnlessSpelledInSource`, which limits matches to source-spelled enum constructs.

## Dependencies
Depends on `../ClangTidyCheck.h` and clang-tidy matcher types through the base interface.

## Integration Points
Implemented by `EnumInitialValueCheck.cpp` and documented as `readability/enum-initial-value`. The readability module instantiates the class for that check name.

## Risks
The header contains only coarse option state; behavior depends on implementation heuristics for sequential and bitmask-like enums. New options would need to be stored here and in the implementation's `storeOptions`.

## Test/Build Signals
Build validates override signatures. Tests should verify both option defaults and explicit option changes.
