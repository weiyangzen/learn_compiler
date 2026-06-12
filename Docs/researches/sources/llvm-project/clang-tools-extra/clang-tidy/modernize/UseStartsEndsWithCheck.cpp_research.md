# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStartsEndsWithCheck.cpp

## Purpose
Implements the `modernize-use-starts-ends-with` check, recognizing verbose `find`, `rfind`, `compare`, and `substr` idioms that can be expressed as `starts_with` or `ends_with` when the target class offers such APIs.

## Important APIs/Data Structures
Key helpers include `isNegativeComparison`, `NotLengthExprForStringNode`, and the custom `lengthExprForStringNode` matcher. The check binds `find_expr`, `find_fun`, `needle`, and either `starts_with_fun` or `ends_with_fun` to drive diagnostics and fixes.

## Control Flow
`registerMatchers` builds six pattern families for prefix and suffix tests, then `check` chooses the replacement method, skips macros and invalid argument shapes, extracts the needle source text, and emits removals/replacements around the original comparison expression.

## Dependencies
Depends on clang AST matchers, `Lexer`, `utils::areStatementsIdentical`, and local matcher utilities. It reads class method availability instead of assuming only standard string types.

## Integration Points
Integrated as a clang-tidy modernize check through its header and module registration outside this file. It relies on source ranges being token-addressable to produce fix-its.

## Risks
Risk centers on source rewriting: nested macros, overloaded string-like APIs, and length expressions that are semantically equivalent but not syntactically identical may be skipped or produce no fix. Negative comparisons must preserve boolean polarity.

## Test/Build Signals
Build signal is compilation with clang AST matcher APIs. Test signal should cover each idiom, positive/negative comparison, macro suppression, custom method spellings, string literals, `strlen`, and `size`/`length` length checks.
