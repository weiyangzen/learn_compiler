# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MacroToEnumCheck.cpp

## Purpose
Implements `modernize-macro-to-enum`, grouping adjacent object-like macros that define integral constants and offering an anonymous enum replacement.

## Important APIs/data structures
Defines `EnumMacro`, `MacroList`, `IncludeGuard`, and `FileState`. `MacroToEnumCallbacks` tracks macro groups, nested file state, conditional scopes, expression identifiers that invalidate candidates, and include-guard scanning. It uses `IntegralLiteralExpressionMatcher` to validate macro replacement tokens.

## Control flow
Preprocessor callbacks track file entry/exit, includes, macro definitions/undefinitions, conditionals, pragmas, and end-of-main-file. Valid object-like macros with integral literal expressions and consecutive spacing are grouped. Conditionals, includes, undefined macros, function-like macros, and expression identifier usage invalidate groups. At end of main file, remaining groups are diagnosed and fixed by inserting `enum {`, removing `#define`, inserting `=`, adding commas, and closing with `};`. An AST matcher on top-level declarations invalidates macro ranges that overlap real declarations.

## Dependencies
Depends on clang preprocessor callbacks, lexer/source manager, AST matchers, `IntegralLiteralExpressionMatcher`, and LLVM algorithms.

## Integration points
The header stores a raw pointer to the active callback so AST checks can invalidate preprocessor candidates.

## Risks
Candidate grouping is source-layout sensitive. Include guards must not become enum constants. Identifiers used in conditional expressions must invalidate macros to avoid changing preprocessor semantics. Fix-its assume ordinary `#define NAME VALUE` layout.

## Test/build signals
Tests should cover adjacent groups, comments/blank-line boundaries, include guards, `#pragma once`, conditionals, undef, function-like macros, C literal-size restrictions, top-level declaration invalidation, and emitted enum fix-its.
