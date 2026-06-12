# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionValueFormat.h

## Purpose
Declares a format-enum option value for LLDB data display formats.

## Important APIs/Data Structures
`OptionValueFormat` stores current/default `lldb::Format` values and implements `eTypeFormat`, dump, JSON, string parsing, clear, default comparison, and getters/setters.

## Control Flow
Parsing resolves textual format names or format characters into an `lldb::Format`. Clear restores the default; consumers read the current enum to choose scalar/value rendering.

## Dependencies
Depends on `OptionValue.h` and LLDB format enumerations pulled through base headers.

## Integration Points
Used by memory, expression, variable, and settings paths that select how data is printed. It participates in generic `GetValueAs<lldb::Format>`.

## Risks
Format aliases and enum values must stay aligned with parser and dumper tables. Changing defaults can alter command output and tests that compare textual value rendering.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
