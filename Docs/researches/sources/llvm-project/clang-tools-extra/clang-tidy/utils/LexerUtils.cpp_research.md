# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/LexerUtils.cpp

## Purpose
`LexerUtils.cpp` implements token and source-range helpers used by clang-tidy checks when creating safe fix-its.

## Important APIs/data structures
- Previous/next token helpers wrap `Lexer::findPreviousToken()` and raw token lookup.
- `rangeContainsExpansionsOrDirectives()` detects macro locations, lexer failures, and `#` tokens in a range.
- `CommentToken` collection functions raw-lex comments in a file range.
- `findTokenTextInRange()` finds a token by predicate and returns a char range through the next token.
- `getQualifyingToken()` finds the `const`, `volatile`, or `restrict` token responsible for a type qualifier.
- `getUnifiedEndLoc()` and `getLocationForNoexceptSpecifier()` normalize edit locations around statements and function declarators.

## Control flow
Most helpers validate locations and macro IDs before raw lexing. Comment and token-range functions normalize to a file char range, decompose file IDs and offsets, then lex from the original buffer. Statement end logic descends to the relevant child statement and adds a semicolon when needed. Noexcept insertion scans either from the function begin for empty parameter lists or after the last parameter.

## Dependencies
The file depends on Clang `Lexer`, `SourceManager`, `LangOptions`, `ASTContext`, statement and declaration classes, and LLVM callback utilities.

## Integration points
These helpers are used by fix-it utilities and checks that must reason about exact token spelling. `FixItHintUtils.cpp` uses previous-token and token-kind search; `FormatStringConverter.cpp` uses comment-skipping next-token lookup for wrapping arguments.

## Risks
Raw lexing only works on contiguous file ranges and deliberately rejects unmappable macro ranges. Some helpers use source-location ordering and token offsets, so malformed code, macro expansions, comments, or unusual trigraph/token spelling may produce invalid locations rather than fixes.

## Test/build signals
Tests should cover macro and non-macro ranges, comments, directives, semicolon inference, qualifier tokens around templates, and noexcept insertion for empty and non-empty parameter lists. Build coverage comes from clang-tidy utils consumers.
