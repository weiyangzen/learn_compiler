# Research: sources/llvm-project/lldb/source/Interpreter/OptionValueFileColonLine.cpp

## Purpose
Implements parsing and display for source locations of the form `file:line[:column]`. It is intended for settings or options that need a compact file/line/column specifier.

## Important APIs and Data Structures
- Stores `m_file_spec`, `m_line_number`, and `m_column_number` with LLDB invalid sentinels.
- `SetValueFromString` parses ambiguous colon-separated input using right splits.
- `AutoComplete` delegates to the configured completion mask, normally source-file completion.

## Control Flow
Assign/replace require a non-empty value. The parser splits from the right: the last field is line or column, and the preceding field is treated as a line only if it parses as an integer. This preserves filenames containing colons where possible. Parsed file names become native-style `FileSpec`s. Clear resets and notifies; unsupported operations use base errors.

## Dependencies
Uses `OptionValueFileColonLine.h`, `CommandCompletions`, `CommandInterpreter`, `Args`, `State`, and `FormatManager` formatting helpers.

## Integration Points
Constructed by `Property` for `eTypeFileLineColumn` settings. Completion integrates with the command interpreter source-file completion infrastructure.

## Risks
The `file:line:column` syntax is inherently ambiguous for filenames ending in colon-number text. The code documents this tradeoff and assumes such names are rare. Empty input and bad numeric fields produce user-facing `Status` errors.

## Test/Build Signals
Tests should include `file:line`, `file:line:column`, filenames containing colons, invalid line/column strings, clear behavior, and source-file completion behavior.
