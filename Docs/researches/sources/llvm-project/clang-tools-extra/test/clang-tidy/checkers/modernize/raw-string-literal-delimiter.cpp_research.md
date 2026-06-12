# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/raw-string-literal-delimiter.cpp

## Purpose
This is a focused test for delimiter selection in `modernize-raw-string-literal`. It verifies that a configured delimiter stem is used and that the checker can avoid delimiter collisions inside the literal payload.

## Important APIs/Data Structures
The file uses `char const *const` initializers with escaped string literals containing backslashes, quotes, and text that could collide with raw literal terminators. The checker options under test are `DelimiterStem` and `ReplaceShorterLiterals`.

## Control Flow
The harness runs the checker with `DelimiterStem: "str"` and `ReplaceShorterLiterals: true`. One literal should be rewritten with the requested `str` delimiter, and another collision-oriented example documents the expected numbered fallback style.

## Dependencies
The test depends only on clang-tidy's raw string literal checker and FileCheck-style fix verification. There are no headers or runtime dependencies.

## Integration Points
It exercises the option parser for checker configuration and the raw-literal delimiter generator used by fix-it emission. It also provides coverage for the interaction between string contents and generated raw literal sentinels.

## Risks
Delimiter generation can produce invalid raw strings if the delimiter appears in the payload, or unstable fixes if the chosen fallback numbering changes. Short literals are included because replacement length policy changes could affect whether diagnostics are emitted.

## Test/Build Signals
The `RUN` line uses `%check_clang_tidy` with `modernize-raw-string-literal` and explicit check options. Passing signals are the warning comments and the expected fixed raw literal spelling using `R"str(...)str"` or a collision-safe delimiter.
