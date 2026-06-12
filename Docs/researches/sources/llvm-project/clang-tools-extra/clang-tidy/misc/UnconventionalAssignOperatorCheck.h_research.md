# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UnconventionalAssignOperatorCheck.h

## Purpose
Declares the C++ check for assignment operators that do not follow conventional signatures and return behavior.

## Important APIs/Data Structures
`UnconventionalAssignOperatorCheck` derives from `ClangTidyCheck`, gates to C++, and overrides matcher registration and `check`.

## Control Flow
The implementation registers multiple assignment-operator matchers and diagnoses bound failures during `check`.

## Dependencies
Includes clang-tidy base APIs.

## Integration Points
Registered as `misc-unconventional-assign-operator`.

## Risks
No configurable policy is exposed; conventional assignment rules are fixed in implementation.

## Test/Build Signals
Build should verify C++ AST matcher override declarations. Tests should cover all diagnostic categories.
