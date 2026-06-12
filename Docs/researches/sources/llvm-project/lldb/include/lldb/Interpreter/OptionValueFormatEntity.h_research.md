# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionValueFormatEntity.h

## Purpose
Declares an option value for parsed `FormatEntity` templates used in prompt/status/output customization.

## Important APIs/Data Structures
`OptionValueFormatEntity` stores current and default `FormatEntity::Entry` values, implements `eTypeFormatEntity`, dump, JSON, parsing, clear, default comparison, completion, and current/default accessors.

## Control Flow
Construction parses the default format. Later parsing converts a user format string into a `FormatEntity::Entry`; completion can suggest entity variables. Clear restores the default parsed entry.

## Dependencies
Depends on `FormatEntity` and `OptionValue.h`.

## Integration Points
Integrated with settings that accept format-entity strings, such as prompts, thread/frame formats, and scripted display text.

## Risks
Invalid format strings should fail without corrupting the current/default parsed entries. Completion and parser support must evolve with `FormatEntity` variable syntax. JSON/string export must represent the original semantic format, not an opaque parsed tree.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
