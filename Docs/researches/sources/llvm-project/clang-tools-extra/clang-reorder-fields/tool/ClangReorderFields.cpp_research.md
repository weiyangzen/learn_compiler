# Research: sources/llvm-project/clang-tools-extra/clang-reorder-fields/tool/ClangReorderFields.cpp

## Purpose
This file implements the command-line interface for reordering fields in a named C/C++ record.

## Important APIs and Data Structures
CLI options are `-record-name`, comma-separated `-fields-order`, and `-i`. It uses `CommonOptionsParser`, `RefactoringTool`, `ReorderFieldsAction`, `newFrontendActionFactory`, `Rewriter`, `SourceManager`, and diagnostic infrastructure.

## Control Flow
`main` parses options with one or more source files, creates a refactoring tool, constructs the action, and either runs/saves replacements in-place or runs the tool, applies replacements to a rewriter, and writes rewritten buffers for the requested files to stdout.

## Dependencies
It depends on `ReorderFieldsAction.h`, Clang diagnostics, file/source managers, frontend text diagnostics, rewriter, refactoring/tooling APIs, LLVM command line, and filesystem support.

## Integration Points
The CLI delegates all AST-specific logic to `ReorderFieldsAction`. It controls whether replacements are persisted or printed.

## Risks
Non-inplace mode writes each requested file's edit buffer to stdout sequentially without separators. `cantFail(FileMgr.getFileRef(File))` assumes files are available after parsing.

## Test/Build Signals
Tests should verify required option handling, multiple input files, stdout content, in-place save behavior, and propagation of action failure exit codes.
