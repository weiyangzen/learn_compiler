# Research: sources/llvm-project/clang-tools-extra/unittests/clang-query/QueryEngineTest.cpp

## Purpose

This file tests clang-query command execution against real AST units. It verifies query output, output mode toggles, root binding behavior, invalid top-level matcher handling, and variable substitution through `let` and `unlet`.

## Important APIs and Data Structures

- `QueryEngineTest` builds two `ASTUnit` instances from small source strings and stores them in a `QuerySession`.
- `QuerySession` owns output-mode flags such as `PrintOutput`, `DetailedASTOutput`, `DiagOutput`, and `BindRoot`.
- Query classes include `NoOpQuery`, `InvalidQuery`, `HelpQuery`, `MatchQuery`, `SetExclusiveOutputQuery`, `EnableOutputQuery`, `SetQuery<bool>`, and parser-produced `LetQuery`.
- `DynTypedMatcher` and AST matcher functions such as `functionDecl`, `hasName`, and `isMain` provide matchers.
- `llvm::raw_string_ostream` captures user-visible query output.

## Control Flow

The fixture builds ASTs for `foo.cc` and `bar.cc`. The `Basic` test runs query objects directly, clears the output buffer between checks, and verifies command success/failure and output substrings for diagnostic, print, detailed AST, combined output, disabled root binding, and invalid matcher cases. `LetAndMatch` uses `QueryParser::parse` to define string and matcher variables, match with the variable, remove a variable, and confirm later parsing reports the missing value.

## Dependencies

The file includes `Query.h`, `QueryParser.h`, `QuerySession.h`, AST matcher headers, dynamic matcher values, ASTUnit, Clang tooling, LLVM helpers, and GoogleTest. It depends on Clang's AST builder and matcher runtime.

## Integration Points

This is the execution-level counterpart to `QueryParserTest.cpp`. It connects parsed or direct query objects with `QuerySession`, AST units, and emitted output formatting.

## Risks

The tests assert substrings rather than full output, which tolerates some formatting changes but may miss ordering issues. They still depend on stable source locations from `buildASTFromCode` and stable matcher names. Changes to default query output modes or root binding text can break expectations.

## Test and Build Signals

The fixture contributes `QueryEngineTest.Basic` and `QueryEngineTest.LetAndMatch` to `ClangQueryTests`. Passing tests signal that query execution and session state transitions work on multiple AST inputs.
