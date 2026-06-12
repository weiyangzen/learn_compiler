# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-declaration-ignore-macros.cpp

## Purpose
Option-specific test for `readability-redundant-declaration` with `IgnoreMacros: true`.

## Important APIs/Data Structures
Uses ordinary extern declarations plus macro helpers `DECLARE` and `DEFINE` that emit declarations/definitions.

## Control Flow
The non-macro redundant declaration should warn and be fixed. Macro-origin declaration pairs should be left untouched, with `CHECK-FIXES` confirming macro calls remain.

## Dependencies
Depends on clang-tidy option parsing, declaration redeclaration chains, and macro source location classification.

## Integration Points
Complements the main redundant-declaration tests by asserting macro suppression behavior.

## Risks
Macro-generated declarations are often intentional API patterns. Rewriting them can damage reusable declaration macros or produce confusing fixes.

## Test/Build Signals
Passing requires the ordinary redundant declaration warning and no macro-origin deletion.
