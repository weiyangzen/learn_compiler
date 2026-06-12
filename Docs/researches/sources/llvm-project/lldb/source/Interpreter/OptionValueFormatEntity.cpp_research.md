# Research: sources/llvm-project/lldb/source/Interpreter/OptionValueFormatEntity.cpp

## Purpose
Implements format-string option values backed by `FormatEntity::Entry`. It parses LLDB format entity strings, escapes backticks for dumping, serializes the current format, and provides completion for format entity variables.

## Important APIs and Data Structures
- `m_default_entry` and `m_current_entry` hold parsed format entity trees.
- `m_default_format` and `m_current_format` retain original strings.
- `FormatEntity::Parse` validates and builds entries.
- `EscapeBackticks` preserves command-substitution-sensitive characters when dumping.

## Control Flow
Construction parses a non-empty default. Clear restores default entry/string and clears set state. Assign/replace parses the new string, updates current state on success, marks set state, and notifies; parse failures return `Status`. Dump prints quoted, escaped current/default strings. Completion delegates to `FormatEntity` completion support through the command interpreter.

## Dependencies
Depends on `OptionValueFormatEntity.h`, `Module`, `CommandInterpreter`, `OptionValue`, `Stream`, and `StringList`.

## Integration Points
Created by `Property` for `eTypeFormatEntity` settings and used wherever LLDB settings control prompt, thread, frame, or summary formatting.

## Risks
Default parse failures silently leave empty defaults. Backtick escaping is output-only; callers setting strings still need proper command quoting before reaching this parser.

## Test/Build Signals
Tests should cover valid/invalid format entity strings, default restoration, backtick dump escaping, JSON string output, and completion for format entity variables.
