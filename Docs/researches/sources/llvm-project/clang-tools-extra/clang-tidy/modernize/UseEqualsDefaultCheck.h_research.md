# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseEqualsDefaultCheck.h

## Purpose
Declares the equals-default modernization check.

## Important APIs/Data Structures
`UseEqualsDefaultCheck` derives from `ClangTidyCheck` and stores `IgnoreMacros`.

## Control Flow
The check is active for C++11 and later, stores options, registers matchers, and checks matched special member functions.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-equals-default`. Header examples document in-class and out-of-line defaulting.

## Risks
The header-level purpose is broad; implementation must be conservative because defaulted special members are not always equivalent to empty user-provided bodies.

## Test/Build Signals
Build validates override signatures. Tests should verify `IgnoreMacros` serialization and documented examples.
