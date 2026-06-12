# Research: sources/llvm-project/clang-tools-extra/clang-move/tool/ClangMove.cpp

## Purpose
This file implements the `clang-move` CLI that parses move options, runs the refactoring action, creates destination files, and writes or dumps replacements.

## Important APIs and Data Structures
Options include `-names`, `-old_header`, `-old_cc`, `-new_header`, `-new_cc`, dependency direction booleans, `-style`, `-dump_result`, and `-dump_decls`. It uses `RefactoringTool`, `MoveDefinitionSpec`, `ClangMoveContext`, `DeclarationReporter`, `Rewriter`, and JSON-like output helpers.

## Control Flow
`main` parses options, rejects simultaneous old/new dependency directions, appends `-fparse-all-comments`, builds the move context, and runs `ClangMoveActionFactory`. Dump-decls mode prints collected declarations and exits. Otherwise it creates new files, applies formatted replacements, optionally dumps rewritten content as JSON, or overwrites changed files.

## Dependencies
It depends on `Move.h`, Clang text diagnostics, rewrite/refactoring/tooling APIs, LLVM command-line/path/process/signal/YAML helpers, and filesystem support.

## Integration Points
This CLI is the primary entry point for the `clangMove` library. Dump modes are integration points for callers that want preview output rather than direct file updates.

## Risks
New output files are created before replacement application. JSON output is hand-written with YAML escaping. `CreateNewFile` uses create-always behavior, so existing new files may be overwritten.

## Test/Build Signals
Tests should cover option validation, dump-decls, dump-result JSON, file creation errors, formatted replacement application, and include-cycle rejection.
