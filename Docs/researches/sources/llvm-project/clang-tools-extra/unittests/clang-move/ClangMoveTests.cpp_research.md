# Research: sources/llvm-project/clang-tools-extra/unittests/clang-move/ClangMoveTests.cpp

## Purpose

This file tests clang-move's ability to move class declarations and definitions between headers and implementation files, update includes and guards, preserve formatting and comments, handle dependencies, and report movable declarations.

## Important APIs and Data Structures

- `MoveDefinitionSpec` describes names to move, old and new header/source files, and dependency direction flags.
- `runClangMoveOnCode` creates in-memory files with `RewriterTestContext`, constructs `ClangMoveContext`, runs `ClangMoveActionFactory`, applies formatted replacements, and returns rewritten file contents.
- `DeclarationReporter` collects declaration metadata for dump/reporting tests.
- Test fixtures use large string constants for original and expected header/source contents.
- `formatAndApplyAllReplacements` applies clang-move edits through the rewriter.

## Control Flow

Most tests construct a `MoveDefinitionSpec`, run `runClangMoveOnCode`, and compare rewritten old/new files. The suite covers moving both header and source, header-only moves, source-only moves, missing classes, self-including headers, move-all behavior, multiple classes, partial move behavior, macro-related declarations and definitions, formatted namespace output, old-to-new and new-to-old dependency includes, and declaration dumping.

## Dependencies

The file includes `Move.h`, `RewriterTestContext.h`, Clang format, frontend, diagnostics, rewrite, refactoring and tooling headers, LLVM `StringRef`, GoogleMock matchers, and GoogleTest. It depends on virtual file rewriting and Clang parsing with `-std=c++11`, `-fparse-all-comments`, and `-I.`.

## Integration Points

This is an end-to-end integration layer for clang-move's frontend action, replacement generation, formatting, and declaration-reporting surfaces. It also tests path normalization behavior across Windows and non-Windows working directories.

## Risks

The expected strings are exact and sensitive to clang-format, include guard generation, namespace formatting, and comment movement. Macro cases are especially fragile because source locations inside macro expansions are constrained. The helper normalizes `./foo.h` paths, so path behavior changes can affect map keys and results.

## Test and Build Signals

The file contributes `TEST(ClangMove, ...)` cases to the `ClangMoveTests` target. Passing tests signal that clang-move still produces the expected file rewrites and declaration-reporting output for representative move scenarios.
