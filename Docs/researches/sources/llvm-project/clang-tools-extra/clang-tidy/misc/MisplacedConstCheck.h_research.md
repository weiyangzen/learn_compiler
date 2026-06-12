# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/MisplacedConstCheck.h

## Purpose
Declares the check for misplaced `const` on pointer typedefs and type aliases.

## Important APIs/Data Structures
`MisplacedConstCheck` derives from `ClangTidyCheck`, has an inline constructor, and overrides `registerMatchers` and `check`.

## Control Flow
The implementation registers a typedef/type-alias matcher and diagnoses matched declarations immediately.

## Dependencies
Only the clang-tidy base class is included in the header.

## Integration Points
Registered as `misc-misplaced-const` by the misc module.

## Risks
No configurable state is exposed, so exclusions and type handling live entirely in the implementation.

## Test/Build Signals
Build should confirm override declarations. Tests should verify matching across both typedef forms.
