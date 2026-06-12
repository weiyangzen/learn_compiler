# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupValueObjectDisplay.cpp

## Purpose
This file implements display options for commands that print `ValueObject` instances, including dynamic values, synthetic providers, recursion depth, raw output, summaries, locations, validators, and element counts.

## Important APIs/Data Structures
Important APIs are `GetDefinitions`, `SetOptionValue`, `OptionParsingStarting`, and `GetAsDumpOptions`. State includes flags such as `show_types`, `show_location`, `flat_output`, `use_object_desc`, `be_raw`, `ignore_cap`, `run_validator`, `use_synth`, `use_dynamic`, depth/count fields, and `elem_count`.

## Control Flow
Parsing maps option short names to state changes. Dynamic type uses `OptionArgParser::ToOptionEnum`; booleans use `OptionArgParser::ToBoolean`; numeric values use LLVM integer parsing with explicit diagnostics. Reset initializes defaults, then consults the current target for preferred dynamic value behavior and maximum child depth. `GetAsDumpOptions` translates the accumulated state into `DumpValueObjectOptions`.

## Dependencies
The implementation depends on `ValueObjectPrinter`, `OptionParser`, `CommandInterpreter`, `OptionArgParser`, `Target`, LLDB dynamic value enums, and type summary pointers.

## Integration Points
Expression, frame variable, and value printing commands can use this group to produce a consistent `DumpValueObjectOptions` object. It connects command-line display preferences to the data formatter subsystem.

## Risks
Defaults depend on the active target, so commands without a target behave differently from commands with one. `--raw-output` overrides several formatting behaviors and can bypass user expectations from data formatters. Optional `--no-summary-depth` has special empty-argument behavior that must be preserved by option parsing.

## Test/Build Signals
Tests should verify each option's effect on `DumpValueObjectOptions`, target-dependent defaults, invalid numeric/boolean diagnostics, raw output, object-description compact display, and validator toggling.
