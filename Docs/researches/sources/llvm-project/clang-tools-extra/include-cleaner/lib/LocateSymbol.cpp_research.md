# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/LocateSymbol.cpp

## Purpose
Finds source or logical standard-library locations that provide a symbol.

## Important APIs/data structures
Implements `locateSymbol`, with helpers `declHints`, `locateDecl`, and `locateMacro`. Uses `Symbol`, `SymbolLocation`, `Hinted`, `Hints`, `tooling::stdlib::Recognizer`, and `tooling::stdlib::Symbol`.

## Control flow
Declarations are first checked against stdlib recognition; otherwise every redeclaration location is returned with completeness hints. Macros are checked against stdlib symbol mapping by language mode, otherwise their definition location is returned.

## Dependencies
Depends on `AnalysisInternal.h`, `Types.h`, clang AST declarations/templates, and clang tooling standard-library inclusion mappings.

## Integration points
Feeds provider discovery in `FindHeaders.cpp` and HTML reporting.

## Risks
Forward declarations, foreign declarations, redeclaration ordering, and stdlib recognizer coverage can affect provider accuracy. Comments note missing physical-location signaling for recognized stdlib symbols.

## Test/build signals
Provider-related include-cleaner unit and CLI tests indirectly exercise this mapping.
