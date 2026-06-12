# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-parentheses-allowed-decls.cpp

## Purpose
Tests `readability-redundant-parentheses` when `AllowedDecls` is empty, ensuring declaration-related parentheses that might normally be allowed become diagnostic targets.

## Important APIs/Data Structures
Defines a small `std` namespace stub and function using parenthesized expressions/declarations. The key option is `readability-redundant-parentheses.AllowedDecls: ""`.

## Control Flow
The run expects warnings and fixes for parentheses that are no longer exempt under the empty allow-list configuration.

## Dependencies
Depends on clang-tidy option parsing and expression/declaration parenthesis analysis.

## Integration Points
Option-specific companion to the main redundant-parentheses test.

## Risks
Allowed-declaration filtering must be exact; otherwise user configuration may not suppress or enable the intended diagnostics.

## Test/Build Signals
Passing requires 2 warnings and 2 fix checks.
