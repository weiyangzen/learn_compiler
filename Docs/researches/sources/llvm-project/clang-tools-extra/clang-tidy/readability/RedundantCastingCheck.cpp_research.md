# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantCastingCheck.cpp

## Purpose
Implements `readability-redundant-casting`, finding explicit casts where source and destination types are effectively the same and offering removal fix-its.

## Important APIs/Data Structures
Important helpers include recursive `areTypesEqual`, `binaryOperatorOperandsTypesEqualToOperatorResultType`, and `getSourceExprDecl`. Options are `IgnoreMacros`, `IgnoreTypeAliases`, and `IgnoreImplicitCasts`.

## Control Flow
`registerMatchers` binds explicit cast expressions, destination and source types, and the source expression, excluding constructor/user-defined conversions and some functional casts. `check` rejects rvalue-reference binding changes, compares non-reference types, checks binary operand cast necessity, skips macros when configured, emits removal fix-its around the source expression, and adds notes identifying the declaration that supplied the source type.

## Dependencies
Uses clang AST, type APIs, AST matchers, lexer token end calculation, and clang-tidy fix-it utilities for preserving statement parentheses.

## Integration Points
Registered as `readability-redundant-casting`. It integrates with diagnostics by emitting primary warnings plus explanatory notes on constructors, functions, fields, parameters, variables, enum constants, bindings, and non-type template parameters.

## Risks
Type alias handling is subtle. Removing casts around binary operators can change overload or arithmetic behavior if operand checks are wrong. Macro and paren handling are key fix-it safety points.

## Test/Build Signals
Tests should cover C-style, functional, and static casts; aliases; binary operators; init lists; bit-fields; macros; and note locations.
