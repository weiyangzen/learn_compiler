# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/AvoidEndlCheck.cpp

## Purpose
Implements `performance-avoid-endl`, warning that `std::endl` flushes streams and suggesting newline output instead.

## Important APIs/Data Structures
Important matchers find either `operator<<` with RHS `::std::endl` or direct `std::endl(stream)` calls; diagnostics use lexer source text and fix-it replacements.

## Control Flow
`check` distinguishes decl-ref streaming from function-call form. It replaces streamed `std::endl` with `'\n'`, or rewrites `std::endl(arg)` as `arg << '\n'` when source text is available.

## Dependencies
Depends on C++ AST matchers, `Lexer`, and clang AST expression classes.

## Integration Points
Integrated as a C++ performance check with source-spelled traversal.

## Risks
Risks include macro/source-range issues and the current inability to merge a preceding string literal with `\n`.

## Test/Build Signals
Tests should cover streaming, direct call form, aliases/qualified names, macros, empty source text fallback, and C++ language gating.
