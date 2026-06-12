# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseEqualsDeleteCheck.h

## Purpose
Declares the equals-delete modernization check.

## Important APIs/Data Structures
`UseEqualsDeleteCheck` stores `IgnoreMacros`, gates on C++11, and requests source-spelled traversal.

## Control Flow
The check follows the standard matcher/check lifecycle and serializes its macro option.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-equals-delete`. The header comment states both responsibilities: add `= delete` and recommend public relocation.

## Risks
Because relocation has no fix-it, users must manually adjust access control after the diagnostic.

## Test/Build Signals
Build validates overrides. Tests should verify C++11 gating and `IgnoreMacros` behavior.
