# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/FormatTests.cpp

## Purpose

This file tests clangd's incremental formatting behavior after a user types a character, especially newline and closing brace edits. It verifies that `formatIncremental()` produces source edits that keep cursor placement sensible while preserving comment continuation, indentation, previous-line formatting, and brace-triggered cleanup.

## Important APIs/data structures

- `afterTyped()` is the main helper. It reads cursor-marked input through `Annotations`, converts the cursor point with `positionToOffset()`, calls `formatIncremental()`, merges returned `tooling::Replacement`s, applies them, and reinserts the transformed cursor with `transformCursorPosition()`.
- `expectAfterNewline()` specializes expectations for typing `"\n"` with the Google C++ style by default.
- `expectAfter()` allows arbitrary typed text, used for the `"}"` formatting trigger.
- `clang::format::FormatStyle` is customized in the tab-indentation case to cover `UseTab`, `TabWidth`, and `IndentWidth`.

## Control flow

Each test case supplies a before string containing `^`, a typed token, and the expected formatted result. The helper translates from annotated source to offsets, invokes incremental formatting, merges and applies replacements, moves the cursor through the edit set, and compares the final annotated text.

`SplitComment` focuses on continuing `//` and `///` comments, cleaning whitespace, preserving editor-supplied slashes, aligning trailing comments, and handling tab indentation. `Indentation` checks structural indentation after control statements, nested calls, braces, access specifiers, and mismatched bracket situations. `FormatPreviousLine` confirms the line before the cursor is formatted while unrelated earlier text remains unchanged. `Annoyances` guards against deleting user-entered blank lines in some cases and documents one known FIXME. `FormatBrace` verifies that typing `}` can reformat an initializer list into the expected compact style.

## Dependencies

The file includes `Format.h`, `Annotations.h`, `SourceCode.h`, Clang format APIs, Clang tooling replacements, LLVM error utilities, and gtest/gmock. Its behavior depends on clangd formatting helpers, Clang's style engine, and replacement application from `clang::tooling`.

## Integration points

This suite exercises formatting paths used by editor integrations for on-type formatting. The cursor transform is an important integration point: even when source text changes, the visible editor caret must remain at the logical insertion point. Comment continuation and previous-line formatting directly affect interactive typing in LSP clients.

## Risks

Formatting output is style-sensitive and can change when Clang format algorithms evolve. The tests merge multiple replacements and treat merge failures as test failures, so overlapping edits are caught early. Cursor movement can regress independently of textual formatting, which is why the expected strings always include `^`. The FIXME in `Annoyances` marks a known behavior where an extra user newline is removed.

## Test/build signals

The file contributes `FormatIncremental` gtest cases. Passing signals are exact string equality after applying replacements and no replacement-merge or apply failures. The tab case also signals that style-specific indentation settings are honored by incremental formatting.
