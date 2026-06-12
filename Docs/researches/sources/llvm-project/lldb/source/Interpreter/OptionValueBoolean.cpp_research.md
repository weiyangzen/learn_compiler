# Research: sources/llvm-project/lldb/source/Interpreter/OptionValueBoolean.cpp

## Purpose
Implements boolean option values, including display, parsing, clearing, notification, and completions for common boolean spellings.

## Important APIs and Data Structures
- `m_current_value` and `m_default_value` hold boolean state.
- `SetValueFromString` parses with `OptionArgParser::ToBoolean`.
- `AutoComplete` suggests `true`, `false`, and when a prefix exists also `on`, `off`, `yes`, `no`, `1`, and `0`.

## Control Flow
Clear resets and notifies. Assign/replace parse the string, update current value, mark set state, and notify. Failed parse reports either an empty-value error or includes the invalid spelling. Unsupported operations delegate to `OptionValue`.

## Dependencies
Uses `OptionValueBoolean.h`, `OptionArgParser`, `Stream`, `StringList`, POSIX API compatibility, and LLVM helpers.

## Integration Points
Created by `Property` for boolean settings and by the base option factory for boolean array/dictionary elements. Completion integrates with the command interpreter's option-value completion path.

## Risks
Boolean acceptance depends entirely on `OptionArgParser::ToBoolean`, so behavior must remain consistent with command-line option parsing. Empty input is treated distinctly, which tests should pin if diagnostics matter.

## Test/Build Signals
Settings tests should verify accepted spellings, invalid diagnostics, clear/default behavior, JSON inherited from headers, and autocomplete candidates for empty and non-empty prefixes.
