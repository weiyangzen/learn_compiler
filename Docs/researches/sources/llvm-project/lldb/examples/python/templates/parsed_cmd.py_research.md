# Research: sources/llvm-project/lldb/examples/python/templates/parsed_cmd.py

## Purpose
`templates/parsed_cmd.py` provides infrastructure for writing Pythonic LLDB parsed commands. It lets command classes declare options, arguments, value conversions, defaults, option groups, enum values, and completion behavior through Python objects.

## Important APIs and Data Structures
Conversion helpers `to_bool()`, `to_int()`, `to_unsigned()`, and `translate_value()` map selected `lldb.eArgType*` values to Python values. `LLDBOptionValueParser` stores `options_dict` keyed by long option name and `args_array` for argument sets. It contains a `completion_table` mapping LLDB argument types to completion constants.

Important parser methods include `add_option()`, `add_argument_set()`, `make_argument_element()`, `option_parsing_started()`, `set_option_value()`, `set_enum_value()`, `was_set()`, `dest_for_option()`, `is_enum_opt()`, and `determine_completion()`. `ParsedCommand` owns a debugger and parser, exposes command definitions to LLDB, delegates option parsing to the parser, declares abstract `__call__()` and `setup_command_definition()`, and registers commands with `do_register_cmd()`.

## Control Flow
A command subclass is instantiated with a debugger and calls `setup_command_definition()` during construction. The subclass defines options and arguments on `self.get_parser()`. Before each invocation, LLDB calls `option_parsing_started()` to reset defaults and value-set flags. As LLDB parses options, it calls `set_option_value()`. The command's `__call__()` receives parsed positional arguments and reads option values from parser attributes.

## Dependencies
The file depends on `inspect`, `lldb`, `sys`, and `abc.abstractmethod`. `inspect` and `sys` are not central in the shown implementation.

## Integration Points
The main LLDB integration is `command script add -o -p -c <module>.<Class> <program>`, plus parsed-command callbacks such as option definitions, argument definitions, option-setting, and completion hooks described in the module docstring.

## Risks
Integer conversion lacks robust error handling. `was_set()` catches `AttributeError` even though missing `_value_set` would more likely be `KeyError`. `add_option()` uses a local variable named `dict`, shadowing the built-in. Enum setup prints diagnostic text during option definition. Completion handler functions described in the docstring are not implemented in the base class, so subclasses must match LLDB's expected names.

## Test/Build Signals
No concrete command is included. A test subclass should define boolean, integer, enum, no-value, and completion-backed options; verify defaults and `was_set()` behavior; validate command registration; and exercise LLDB help generation.
