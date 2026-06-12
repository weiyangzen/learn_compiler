# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ExplicitConstructorCheck.cpp

## Purpose
Implements `misc-explicit-constructor`, which enforces explicit constructors and conversion operators where implicit conversions are likely unintended, while also warning against explicit copy/move and initializer-list constructors.

## Important APIs/Data Structures
The file uses matchers for non-implicit, non-deleted, non-instantiated constructors and conversion operators. Helper functions detect `std::initializer_list` using canonical template or record types. `ExplicitSpecifier` is used to inspect `explicit`, `explicit(false)`, and dependent explicit expressions.

## Control Flow
`registerMatchers` binds constructors and conversion operators. `check` first handles conversion operators, skipping out-of-line and macro cases and inserting `explicit`. For constructors, it skips out-of-line, zero-argument, and constructors requiring more than one argument. It removes `explicit` from copy/move or initializer-list constructors, ignores already explicit cases and acceptable `explicit(false)` or dependent expressions, and warns/fixes constructors callable with one argument.

## Dependencies
Uses clang AST matchers, `ASTContext`, and `LexerUtils` for locating and removing an existing `explicit` token.

## Integration Points
Registered as `misc-explicit-constructor`; diagnostics may include insertion/removal fix-its.

## Risks
Macro locations are skipped for conversion operators to avoid bad fix-its. Initializer-list detection depends on canonical type shapes. Conditional explicit specifiers require careful handling to avoid false positives.

## Test/Build Signals
Tests should cover constructors with defaults, copy/move constructors, initializer-list constructors, conversion operators, `explicit(false)`, dependent explicit expressions, macros, and fix-it locations.
