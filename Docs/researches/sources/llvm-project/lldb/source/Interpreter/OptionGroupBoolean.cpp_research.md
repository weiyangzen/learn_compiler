# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupBoolean.cpp

## Purpose
This file implements a generic reusable boolean option group. It supports both boolean options requiring explicit values and flag-style options that toggle their default.

## Important APIs/Data Structures
The constructor fills one `OptionDefinition` and initializes `m_value` with default/current values. `SetOptionValue` either toggles the default for no-argument options or parses an explicit value through the underlying option value. `OptionParsingStarting` clears parse state.

## Control Flow
At construction, `no_argument_toggle_default` decides whether `option_has_arg` is `eNoArgument` or `eRequiredArgument`. During parsing, no-argument options set current value to the inverse of default and mark the option as set. Required-argument options delegate string conversion to `m_value.SetValueFromString`.

## Dependencies
The implementation uses LLDB `OptionDefinition`, `OptionParser`, `Status`, and the option value type declared in the header.

## Integration Points
Commands can instantiate this class instead of defining one-off boolean option groups. It plugs into `Options` through the `OptionGroup` interface.

## Risks
Toggle semantics depend on the default value, which can surprise command authors if they expect no-argument flags to always mean true. Explicit parsing behavior depends on the underlying option-value boolean conversion and diagnostics.

## Test/Build Signals
Tests should cover default false and default true toggles, explicit true/false parsing, invalid explicit values, and state reset between parses.
