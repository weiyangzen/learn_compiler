# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/LexerUtilsTest.cpp

## Purpose
This file tests clang-tidy lexer utility functions for finding comments and tokens in source ranges. It focuses on boundary behavior for adjacent comments, trailing comments, invalid ranges, reversed offsets, file ranges, and macro-expanded locations.

## Important APIs/data structures
- Uses `utils::lexer` helpers such as comment collection and token text lookup routines from the clang-tidy lexer utility layer.
- Test snippets are parsed through the clang-tidy test harness to obtain `SourceManager`, AST nodes, and source ranges.
- Local snippets define small structs/functions so tests can locate tokens and comments around declarations and statements.

## Control flow
- Each test constructs a source snippet, identifies a source range of interest, invokes a lexer helper, and asserts returned comments, token locations, or invalid locations.
- Comment tests distinguish adjacent block comments, line comments, comments separated by tokens, and invalid ranges.
- Token tests verify matching within a range, non-matching at the exclusive end boundary, reversed offsets, invalid file ranges, and macro ranges.
- Trailing-comment tests ensure collection stops when encountering real tokens in the range.

## Dependencies
- Depends on clang source-location and lexer behavior, the clang-tidy test harness, LLVM string utilities, and GoogleTest.
- Uses only synthetic code, so no filesystem headers are required.

## Integration points
- Provides low-level safety coverage for clang-tidy checks that manipulate comments or search for token text while producing fix-its.
- Validates assumptions about file locations before higher-level checks rely on these helpers.

## Risks
- Source-range semantics are subtle; off-by-one changes in lexer helper implementation can alter many expectations.
- Macro expansion handling must avoid returning file edits for non-file ranges.
- Tests are sensitive to exact token spelling and source offsets inside raw string snippets.

## Test/build signals
- Build signal: the clang-tidy unittest target must expose the lexer utility functions.
- Runtime signal: GoogleTest assertions confirm expected comments, invalid locations, and token-finding results across edge cases.
