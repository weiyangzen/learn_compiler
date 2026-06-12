# Research: sources/llvm-project/clang-tools-extra/clang-query/QueryParser.cpp

## Purpose
This file implements clang-query command parsing and completion, translating text lines into query objects or completion candidates.

## Important APIs and Data Structures
It defines lexical helper `lexWord`, template helper `LexOrCompleteWord`, parsed command/variable enums, parser routines for bool, output kind, traversal kind, matcher expressions, and command endings.

## Control Flow
Parsing starts by lexing a command word, handling comments/no-ops recursively, then dispatching to help, quit, let, match, set, enable, disable, unlet, or file. Let and match commands delegate matcher parsing to `ast_matchers::dynamic::Parser`. `endQuery` rejects unexpected trailing input while preserving remaining file content after newlines. Completion mode records possible command/argument completions instead of producing a query.

## Dependencies
It depends on `QueryParser.h`, query/session types, Clang dynamic matcher parser, Clang char info, LLVM `StringSwitch`, `StringRef`, line editor completion, and optionals.

## Integration Points
The interactive line editor calls `complete`; batch, file, and interactive command execution call `parse`. Named matcher values come from `QuerySession::NamedValues`.

## Risks
Parsing is whitespace/newline-sensitive. `file` consumes the rest of the line as a file path and trims later. Comments are only `#` command/trailing-word style. Completion paths must not accidentally create side effects.

## Test/Build Signals
Tests should cover aliases, invalid commands, trailing comments, multiline command files, completion prefixes, traversal/output parsing, and dynamic matcher diagnostics.
