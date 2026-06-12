# Research: sources/llvm-project/lldb/include/lldb/Utility/AnsiTerminal.h

## Purpose

`AnsiTerminal.h` declares ANSI escape constants and inline helpers for color-token expansion, escape stripping, terminal column measurement, trimming/padding, and word-wrapped terminal output.

## Important APIs and Data Structures

- Macros define ANSI foreground/background colors, text controls, CSI cursor/display commands, and OSC progress commands.
- `ansi::FormatAnsiTerminalCodes()` replaces `${ansi.*}` tokens with escape sequences or removes them.
- `ansi::FindNextAnsiSequence()` splits a string into text, escape sequence, and remainder.
- `ansi::StripAnsiTerminalCodes()`, `ColumnWidth()`, `TrimAtWordBoundary()`, `TrimAndPad()`, and `OutputWordWrappedLines()` handle display width and wrapping.

## Control Flow

Formatting scans for `${ansi.` tokens and maps recognized names to escape strings. Stripping and trimming repeatedly locate escape sequences so invisible bytes do not count against visible width. Wrapping trims to a word boundary, emits indentation, and continues through remaining text.

## Dependencies

The header depends on LLVM `ArrayRef`, string refs, locale column-width utilities, Unicode validation, and LLDB `Stream`.

## Integration Points

Command output, help text, diagnostics, and progress UI can use these helpers to produce colorized output while still aligning and wrapping correctly.

## Risks

ANSI parsing is intentionally narrow and recognizes numeric CSI sequences ending in `m` or `G`; unsupported escape forms may remain in visible text. Unicode trimming drops bytes until valid UTF-8 fits, so malformed input behavior should be tested. Width calculations depend on locale support.

## Test/Build Signals

Signals include token replacement with color on/off, stripping without affecting plain text, correct padding with ANSI and Unicode, no invalid UTF-8 after trimming, and word wrapping that respects stream indentation.
