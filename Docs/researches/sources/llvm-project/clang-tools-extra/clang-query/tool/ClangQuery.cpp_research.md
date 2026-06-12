# Research: sources/llvm-project/clang-tools-extra/clang-query/tool/ClangQuery.cpp

## Purpose
This file implements the user-facing `clang-query` executable for interactive or scripted AST matcher exploration.

## Important APIs and Data Structures
Options include `-use-color`, repeated `-c` commands, repeated `-f` command files, and `-preload`. It uses `CommonOptionsParser`, `ClangTool`, `ASTUnit`, `QuerySession`, `QueryParser`, `FileQuery`, and `LineEditor`.

## Control Flow
`main` parses options, rejects incompatible command-file/preload combinations, builds ASTs for source paths, creates a session, then executes commands from `-c`, files from `-f`, or preload plus interactive loop. The interactive loop uses parser completion and stops when `QS.Terminate` is set.

## Dependencies
It depends on query library headers, Clang ASTUnit and Tooling, LLVM command line, line editor, memory buffer, signals, color diagnostics, and optionals.

## Integration Points
This is the CLI entry point for `QueryParser` and `Query` execution. It controls AST construction and diagnostic color argument adjustment before query execution.

## Risks
Partial AST build failures return status 2 from `buildASTs`, leaving incomplete results but continuing with a nonzero final status. `runCommandsInFile` returns the negated `FileQuery::run` result, which is easy to misread.

## Test/Build Signals
Tests should cover option incompatibilities, AST build partial failures, color flag adjustment, command execution ordering, preload behavior, and quit handling.
