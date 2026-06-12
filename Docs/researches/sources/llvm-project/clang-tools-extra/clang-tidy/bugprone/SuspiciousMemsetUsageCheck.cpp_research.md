# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousMemsetUsageCheck.cpp

## Purpose
Detects common `memset` mistakes: using character `'0'` instead of zero, fill values outside unsigned-char range, and swapped fill/size arguments.

## Important APIs/Data Structures
`SuspiciousMemsetUsageCheck` is a `ClangTidyCheck` with `TK_IgnoreUnlessSpelledInSource`, matchers for three `memset` misuse patterns, and fix-it generation for simple replacements/swaps. Includes visible here: `SuspiciousMemsetUsageCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`, `clang/Lex/Lexer.h`, `clang/Tooling/FixIt.h`. Defined functions/methods include `SuspiciousMemsetUsageCheck::registerMatchers`, `SuspiciousMemsetUsageCheck::check`, `FixItHint::CreateReplacement`, `CharSourceRange::getTokenRange`, `tooling::fixit::getText`, `tooling::fixit::createReplacement`. This file registers 3 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `memset fill value is char '0', `; `memset fill value is out of unsigned `; `memset of size zero, potentially swapped arguments`.

## Control Flow
Matchers bind `memset` calls by argument pattern; `check()` evaluates fill/size expressions, emits targeted diagnostics, and may replace character zero with numeric zero or swap textual arguments.

## Dependencies
Uses AST context, AST matchers, `Lexer`, `tooling::FixIt`, constant evaluation, and fix-it hints. Includes visible here: `SuspiciousMemsetUsageCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`, `clang/Lex/Lexer.h`, `clang/Tooling/FixIt.h`. Defined functions/methods include `SuspiciousMemsetUsageCheck::registerMatchers`, `SuspiciousMemsetUsageCheck::check`, `FixItHint::CreateReplacement`, `CharSourceRange::getTokenRange`, `tooling::fixit::getText`, `tooling::fixit::createReplacement`. This file registers 3 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `memset fill value is char '0', `; `memset fill value is out of unsigned `; `memset of size zero, potentially swapped arguments`.

## Integration Points
Integrates as a source-preserving bugprone check for C memory APIs and avoids implicit traversal noise through traversal-kind override.

## Risks
Argument swapping fix-its require reliable source text; non-constant fill values may be unclassified; some out-of-range values rely on intentional truncation.

## Test/Build Signals
Signals include the three matcher bindings, APSInt evaluation, traversal kind, and fix-it availability for char-zero and swapped-argument cases.
