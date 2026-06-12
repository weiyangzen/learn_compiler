# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/raw-string-literal-replace-shorter.cpp

## Purpose
This file tests the default replacement-length policy of `modernize-raw-string-literal`. It documents literals that should not be replaced when the raw form would be longer, plus cases where raw spelling is still worthwhile.

## Important APIs/Data Structures
The data under test is a set of string literal initializers using single quotes, octal escapes, and printable escape sequences. The relevant checker behavior is raw literal conversion, generated delimiter selection, and the default value of `ReplaceShorterLiterals`.

## Control Flow
The harness runs the checker without an explicit `ReplaceShorterLiterals` override. Early examples are negative comments, while the later `ManyQuotes` and `LongOctal` examples expect diagnostics and `CHECK-FIXES` rewrites.

## Dependencies
The file is self-contained and depends on clang-tidy's string literal analysis plus the `check_clang_tidy` script. No external declarations are needed.

## Integration Points
It integrates with the raw string checker's cost heuristic and fix-it printer. It complements the broader raw-string tests by isolating the shorter-or-not decision.

## Risks
A change in raw literal length accounting, delimiter length, or escape interpretation could silently make the expected diagnostic set stale. Octal escapes are especially risky because the checker must preserve the actual character semantics when choosing a raw spelling.

## Test/Build Signals
The single `RUN` invokes `%check_clang_tidy %s modernize-raw-string-literal %t`. The expected build signal is that only the marked longer-benefit examples produce warnings and fixes.
