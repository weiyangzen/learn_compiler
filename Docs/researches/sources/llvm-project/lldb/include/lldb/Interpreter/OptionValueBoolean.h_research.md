# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionValueBoolean.h

## Purpose
Declares the boolean option-value type for flags and settings.

## Important APIs/Data Structures
`OptionValueBoolean` stores current/default booleans, reports `eTypeBoolean`, implements dump, JSON, string parsing, clear, completion, default comparison, conversion to `bool`, assignment, and simple getters/setters.

## Control Flow
Parsing accepts a textual boolean into the current value and marks the value set. Clear restores the default. Completion offers boolean candidates; JSON export returns the current boolean.

## Dependencies
Depends on `OptionValue.h`.

## Integration Points
Used across command options and settings for toggles. It also participates in `OptionValue::GetValueAs<bool>` and `SetValueAs(bool)`.

## Risks
Boolean parsing must align with command-line diagnostics in `Options.h`; accepting ambiguous spellings can change scripts. Direct setters do not necessarily mark `m_value_was_set`, so callers must know whether they are changing state programmatically or recording user input.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
