# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/tools/Main.py

## Purpose
Dexter command-line tool implementation. Module documentation begins: This is the main entry point..

## Important APIs/Data Structures
- class Context extends object at line 178; key methods: __init__.
- function _output_bug_report_message(context) at line 28.
- function get_tools_directory() at line 57.
- function get_tool_names() at line 66.
- function _set_auto_highlights(context) at line 78.
- function _get_options_and_args(context) at line 96.
- function _get_tool_name(options) at line 105.
- function _is_valid_tool_name(tool_name) at line 117.
- function _import_tool_module(tool_name) at line 130.
- function tool_main(context, tool, args) at line 141.
- function main() at line 192.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: red, join, isdir, extend, ExtArgumentParser, add_argument, parse_known_args, get_tool_names, replace, get_tools_directory.

## Dependencies
- imports os
- imports sys
- imports dex.utils (PrettyOutput, Timer)
- imports dex.utils (ExtArgParse)
- imports dex.utils (get_root_directory)
- imports dex.utils.Exceptions (Error, ToolArgumentError)
- imports dex.utils.Imports (load_module)
- imports dex.utils.Logging (Logger)
- imports dex.utils.UnitTests (unit_tests_ok)
- imports dex.utils.Version (version)
- imports dex.utils (WorkingDirectory)
- imports dex.utils.ReturnCode (ReturnCode)

## Integration Points
- Connects to Dexter package modules: dex.utils, dex.utils.Exceptions, dex.utils.Imports, dex.utils.Logging, dex.utils.UnitTests, dex.utils.Version.
- Participates in Dexter subtool discovery, argument parsing, and return-code handling.

## Risks
- CLI option changes can silently break lit RUN lines and user-facing invocation contracts.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
- Contains or supports Python unittest execution paths.
