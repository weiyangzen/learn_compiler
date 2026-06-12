# Research: sources/llvm-project/lldb/include/lldb/Utility/OptionDefinition.h

## Purpose
`OptionDefinition` describes a single LLDB command-line option: names, argument requirements, validation metadata, completion behavior, and help text.

## Important APIs/Data Structures
`struct OptionDefinition` contains `usage_mask`, `required`, `long_option`, `short_option`, `option_has_arg`, `enum_values`, `completion_type`, `argument_type`, and `usage_text`. `HasShortOption` checks whether `short_option` is a printable non-null character.

## Control Flow
Command option tables declare arrays of `OptionDefinition`. The command parser consults each record to match short/long options, require arguments, validate enum values, drive completions, and display usage. `HasShortOption` filters options that should participate in short-option parsing.

## Dependencies
The header depends on LLDB enumerations and private option types, LLVM string/math extras, and standard climits/cstdint.

## Integration Points
It is part of LLDB's command interpreter and option parsing contract. Completion and argument-type fields connect command metadata to completion providers and help generation.

## Risks
Incorrect table values can silently produce bad command parsing, missing completions, or misleading help. The printable short-option check depends on values fitting expected character ranges. Enum option arrays must remain valid for the parser's lifetime.

## Test/Build Signals
Command parser tests should cover required options, short/long forms, argument validation, enum choices, completions, and usage output. Build failures appear in command classes that declare option tables.
