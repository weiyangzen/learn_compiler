# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-missing-comma.cpp

## Purpose
This core fixture tests `bugprone-suspicious-missing-comma` on arrays of string literals where adjacent tokens likely indicate a forgotten comma.

## Important APIs/Data Structures
The file defines `const char *` and `const wchar_t *` arrays such as `Cartoons`, `Colors`, `HttpCommands`, `SmallArray`, `ParentheseArray`, `CorrectlyIndentedArray`, `IncorrectlyIndentedArray`, and `TooManyConcatenatedTokensArray`.

## Control Flow
The checker analyzes initializer layout and token adjacency. Warnings are expected for suspicious adjacent literals and suppressed for small arrays, intended parenthesized concatenation, acceptable indentation, or too many concatenated tokens.

## Dependencies
The RUN line invokes `%check_clang_tidy %s bugprone-suspicious-missing-comma %t`.

## Integration Points
It integrates with lexical token analysis, initializer-list traversal, indentation heuristics, wide-string handling, and default threshold policy.

## Risks
The heuristic can produce false positives in code that intentionally concatenates literals for formatting. Indentation and token-count heuristics are fragile under formatting changes.

## Test/Build Signals
Passing means only likely missing-comma cases produce warnings under default options.
