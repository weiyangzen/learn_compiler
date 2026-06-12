# Research: sources/llvm-project/lldb/source/Commands/OptionsBase.td

## Purpose
Provides the base TableGen classes used by `Options.td` to describe LLDB command options and how they map to `OptionDefinition` fields.

## Important APIs/Data Structures
Defines `Option`, `Groups`, `GroupRange`, `Group`, `Desc`, `Required`, `OptionalArg`, `Arg`, `EnumArg`, `OptionalEnumArg`, `Completions`, `Completion`, and `Validator`. The top comments document how these classes populate `usage_mask`, `required`, `long_option`, `short_option`, `option_has_arg`, `validator`, `enum_values`, `completion_type`, `argument_type`, and `usage_text`.

## Control Flow
This file is declarative TableGen infrastructure. `Options.td` composes these classes; the TableGen backend reads the resulting record fields to emit C++ option tables.

## Dependencies
Depends on the LLDB TableGen backend understanding the field names defined here. Option argument and completion strings must correspond to C++ enum names known to the generator.

## Integration Points
All command option definitions in `Options.td` inherit from these classes. C++ command files indirectly depend on this file through generated `CommandOptions.inc`.

## Risks
Changing field names or defaults affects every generated command option. Group range semantics are inclusive, so off-by-one changes can make valid command-line combinations invalid or vice versa. Documentation comments here are part of the maintenance contract for option authors.

## Test/Build Signals
TableGen generation is the first signal. Broader signals are successful compilation of all command translation units and CLI tests that inspect option help, grouping, required arguments, enum arguments, validators, and completions.
