# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StringLiteralWithEmbeddedNulCheck.cpp

## Purpose
Reports string literals that contain embedded NUL characters where C/C++ APIs may truncate or misinterpret the literal.

## Important APIs/Data Structures
`StringLiteralWithEmbeddedNulCheck` is a `ClangTidyCheck` with matchers for string literals and diagnostic logic that inspects literal contents. Includes visible here: `StringLiteralWithEmbeddedNulCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `StringLiteralWithEmbeddedNulCheck::registerMatchers`, `StringLiteralWithEmbeddedNulCheck::check`. This file registers 3 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `StringLiteral, containsNul`. Diagnostic fragments include: `suspicious embedded NUL character`; `truncated string literal with embedded NUL character`.

## Control Flow
Matcher registration binds string literal uses; `check()` examines embedded NUL positions and diagnoses problematic literals while avoiding benign literal forms where appropriate.

## Dependencies
Uses AST matchers, `StringLiteral`, source locations, and clang-tidy diagnostics. Includes visible here: `StringLiteralWithEmbeddedNulCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `StringLiteralWithEmbeddedNulCheck::registerMatchers`, `StringLiteralWithEmbeddedNulCheck::check`. This file registers 3 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `StringLiteral, containsNul`. Diagnostic fragments include: `suspicious embedded NUL character`; `truncated string literal with embedded NUL character`.

## Integration Points
Runs as a lightweight AST check for literal tokens and reports at the source expression.

## Risks
Some binary-data literals intentionally contain NUL bytes; source spelling and escape sequences can make user intent hard to infer.

## Test/Build Signals
Signals include literal-content scanning, embedded-NUL diagnostic paths, and tests for ordinary, wide, UTF, and concatenated literals.
