# Research: sources/llvm-project/clang-tools-extra/unittests/clang-query/QueryParserTest.cpp

## Purpose

This file tests clang-query's command parser and completion engine. It verifies command classification, error messages, variable assignment parsing, matcher parsing, comment handling, completions, and multi-line command parsing.

## Important APIs and Data Structures

- `QueryParserTest` owns an empty `QuerySession` and exposes `parse(StringRef)` as a wrapper around `QueryParser::parse`.
- Query result types include `NoOpQuery`, `InvalidQuery`, `HelpQuery`, `QuitQuery`, `SetQuery<T>`, `SetExclusiveOutputQuery`, `EnableOutputQuery`, `DisableOutputQuery`, `MatchQuery`, and `LetQuery`.
- `QueryParser::complete` returns `llvm::LineEditor::Completion` entries.
- `QueryRef::RemainingContent` supports parsing one command at a time from multi-command input.

## Control Flow

The tests parse command strings and assert the dynamic query type and important fields or error text. `Set` covers output modes, boolean variables, traversal kinds, and enable/disable syntax. `Match` and `LetUnlet` cover dynamic AST matcher values, string values, and variable deletion. `Comment` checks full-line and trailing comments. `Complete` checks top-level, variable, output-kind, traversal-kind, matcher, and alias completions. `Multiline` checks command sequencing, missing newline failures, multi-line matchers, comments inside matcher expressions, CRLF handling, whitespace trimming, and incomplete-command diagnostics.

## Dependencies

The file includes `QueryParser.h`, `Query.h`, `QuerySession.h`, `llvm/LineEditor/LineEditor.h`, and GoogleTest. It depends on clang-query parser internals and dynamic AST matcher parsing.

## Integration Points

This test defines the command-language contract for clang-query's interactive shell. It feeds execution tests by ensuring parsed `QueryRef` objects have the expected type, state references, values, and remaining content.

## Risks

Many assertions compare exact diagnostic strings, so parser wording changes break tests. Completion ordering is also fixed by the expected vectors. The multi-line tests are sensitive to how matcher parsing consumes newlines and comments.

## Test and Build Signals

The GoogleTest cases run in the `ClangQueryTests` target. Passing tests signal stable parsing, completion, command aliases, and error reporting for clang-query's interactive language.
