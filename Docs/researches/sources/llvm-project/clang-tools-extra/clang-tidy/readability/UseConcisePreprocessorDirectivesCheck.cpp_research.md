# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UseConcisePreprocessorDirectivesCheck.cpp

## Purpose
Implements a preprocessor-callback check that rewrites `#if defined(MACRO)` and negated forms to concise `#ifdef` or `#ifndef`; in C23/C++23 it also handles `#elifdef` and `#elifndef`.

## Important APIs/Data Structures
`IfPreprocessorCallbacks` extends `PPCallbacks`. Its `impl` method raw-lexes the condition text, tracks leading `!` or C++ `not` inversions and parenthesis nesting, extracts the macro identifier, and builds replacement directive names from a two-element replacement array.

## Control Flow
`registerPPCallbacks` installs the callback. `If` always calls `impl` with `ifdef/ifndef`. `Elif` calls `impl` with `elifdef/elifndef` only for C23 or C++23. `impl` accepts only a simple optional-negation `defined` expression with balanced parentheses and no extra tokens, then emits replacements for the directive keyword region and the condition range.

## Dependencies
Uses token kinds, lexer raw lexing, `PPCallbacks`, `Preprocessor`, `SmallString`, and fixed-size `std::array`.

## Integration Points
Registered as `readability-use-concise-preprocessor-directives`; header exposes it as a PP-callback check.

## Risks
Only simple `defined` conditions are rewritten; compound conditions are intentionally ignored. Parenthesis/inversion tracking must remain balanced. `#elifdef` support is gated on language standard.

## Test/Build Signals
Tests should cover `#if defined X`, `#if defined(X)`, negated forms with `!` and C++ `not`, extra-token rejection, nested parentheses, `#elif` in pre/post C23/C++23 modes, and fix-it ranges.
