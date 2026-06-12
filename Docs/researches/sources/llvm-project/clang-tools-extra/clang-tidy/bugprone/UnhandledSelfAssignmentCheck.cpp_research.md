# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnhandledSelfAssignmentCheck.cpp

## Purpose
Implements detection of user-defined copy assignment operators that lack self-assignment handling.

## Important APIs/data structures
Uses option `WarnOnlyIfThisHasSuspiciousField` and a set of AST matcher fragments for self-checks, copy-and-swap/move patterns, nested assignment, template and non-template self-copy, and suspicious fields.

## Control flow
`registerMatchers()` selects user-defined reference-parameter copy assignment operators, excludes explicit `this` comparisons and known safe patterns, optionally requires pointer/smart-pointer/array fields, then binds the operator. `check()` emits one diagnostic at the operator location.

## Dependencies
Uses AST matchers, C++ method/constructor semantics, standard smart pointer template names, and clang-tidy option storage.

## Integration points
The CERT module registers this implementation as `cert-oop54-cpp` and sets its suspicious-field option to false.

## Risks
Pattern recognition is heuristic: custom self-checks, custom swap idioms, and unusual templates can produce false positives or negatives.

## Test/build signals
Tests should include pointer and non-pointer fields, by-value assignment, explicit self-checks, copy-and-swap, nested assignment, templates, and the CERT option override.
