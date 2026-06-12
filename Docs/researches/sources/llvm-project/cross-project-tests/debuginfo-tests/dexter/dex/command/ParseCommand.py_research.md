# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/ParseCommand.py

## Purpose
This file parses Dexter commands embedded in source files. It locates command-looking text, performs limited evaluation in a constrained command namespace, resolves labels and declared addresses, and returns command objects grouped by command name.

## Important APIs/Data Structures
Important public API is `get_command_infos(test_files, source_root_dir)`. Internal helpers include `_get_valid_commands()`, `_find_all_commands_in_file`, `_build_command`, `TextPoint`, `format_parse_err`, `add_line_label`, and `add_address`. Command data is returned as an `OrderedDict` mapping command names to command instances, plus a set of extra source files declared by `DexDeclareFile`.

## Control Flow
The parser reads each source file line by line, searches for registered command names, tracks balanced parentheses across lines, and evaluates the raw command text when complete. It first records `DexLabel` and `DexDeclareAddress` declarations so later commands can use `ref(...)` and `address(...)`. `DexDeclareFile` changes the declared path for following commands without changing the physical file being scanned.

## Dependencies
It imports all top-level command classes, `CommandBase`, `AddressExpression`, `Timer`, and Dexter exception classes. It uses `PurePath`, `defaultdict`, `OrderedDict`, `copy`, and `unittest`.

## Integration Points
This is the bridge from source comments into Dexter's command model. `dex.command.__init__` re-exports `get_command_infos`, and `Debuggers.py` imports it for debugger runs. Parsed command metadata feeds controllers, watches, address resolution, scoring, and source-file expansion.

## Risks
The implementation uses Python `eval`, so safety depends on the restricted globals dictionary and command constructors. Parenthesis tracking is lexical and does not understand strings, so unusual command text could confuse parsing. Command-name searching can match text outside comments by design, and duplicate labels/addresses produce parser errors.

## Test/Build Signals
The embedded `TestParseCommand` unittest covers inline commands, multiline commands, whitespace, escaping, duplicate and bad syntax cases. Runtime signal is a `DebuggerException` with formatted parser diagnostics when parsing fails.
