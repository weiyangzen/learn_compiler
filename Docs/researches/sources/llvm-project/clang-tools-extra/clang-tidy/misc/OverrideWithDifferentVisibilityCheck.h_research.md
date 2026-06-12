# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/OverrideWithDifferentVisibilityCheck.h

## Purpose
Declares the check for virtual overrides whose visibility differs from the base function.

## Important APIs/Data Structures
`OverrideWithDifferentVisibilityCheck` derives from `ClangTidyCheck`, defines enum `ChangeKind { Any, Widening, Narrowing }`, and stores visibility policy, destructor/operator toggles, and ignored function regex strings.

## Control Flow
The implementation maps option strings to `ChangeKind`, builds matchers from the stored settings, and diagnoses mismatches in `check`.

## Dependencies
Includes clang-tidy base APIs and uses `std::vector<StringRef>` through declarations.

## Integration Points
Registered as `misc-override-with-different-visibility`. The enum mapping in the implementation enables clang-tidy configuration parsing.

## Risks
Option defaults and enum string mapping are part of the user-visible contract.

## Test/Build Signals
Tests should cover option serialization and all enum values.
