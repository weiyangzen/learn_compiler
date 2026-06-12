# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/empty-catch.cpp

## Purpose
This file tests `bugprone-empty-catch`, which warns when catch handlers are empty unless configured exceptions or comments justify the empty body.

## Important APIs/Data Structures
It defines `Exception`, `SafeException`, and `WarnException`. Functions cover empty catches, catches that return, catches that rethrow, catches that throw a new exception, allowed exception types, and ignored-comment keywords.

## Control Flow
Each function has a small `try`/`catch` statement. Positive cases have empty handlers for unallowed types or catch-all; negative cases perform handling, throw, match allowed exception types, or include configured keywords in comments.

## Dependencies
It uses `%check_clang_tidy` in C++98-or-later mode with exceptions enabled and a custom config for allowed exception names and comment keywords.

## Integration Points
The test covers catch-body emptiness, type matching against configured exception lists, catch-all behavior, rethrow/new throw recognition, and case-insensitive comment keyword matching.

## Risks
Overly broad comment matching can hide empty catches. Type-name matching must handle qualified names and derived exception types as configured.

## Test/Build Signals
The `RUN` line configures `AllowEmptyCatchForExceptions` and `IgnoreCatchWithKeywords`. Only truly empty, unallowed handlers are expected to warn.
