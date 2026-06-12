# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MathMissingParenthesesCheck.h

## Purpose
Declares `MathMissingParenthesesCheck`, the readability check for making mixed-precedence expressions explicit with parentheses.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, overrides matcher registration, result checking, and source-spelled traversal. It has no options.

## Control Flow
The implementation registers binary-operator matchers and recursively emits diagnostics from `check`.

## Dependencies
Depends on clang-tidy base APIs.

## Integration Points
The class is included by the implementation and registered in the readability module. Source-spelled traversal is important for fix-it clarity.

## Risks
No option state means users cannot tune which operators are considered from this class alone. Behavioral changes require implementation edits.

## Test/Build Signals
Build validates override signatures. Tests should verify the check runs only on source-spelled operator expressions.
