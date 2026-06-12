# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/utils/ExtArgParse.py

## Purpose
shared Dexter utility module. Module documentation begins: Extended Argument Parser. Extends the argparse module with some extra.

## Important APIs/Data Structures
- class ExtArgumentParser extends ArgumentParser at line 42; key methods: error, _print_message, format_usage, format_help, _valid_visible_options, parse_args, add_argument, __init__.
- class TestExtArgumentParser extends TestCase at line 121; key methods: test_did_you_mean.
- function _did_you_mean(val, possibles) at line 23.
- function _colorize(message) at line 33.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: getattr, get_close_matches, splitlines, enumerate, join, vars, format, replace, endswith, Error.

## Dependencies
- imports argparse
- imports difflib
- imports unittest
- imports dex.utils (PrettyOutput)
- imports dex.utils.Exceptions (Error)

## Integration Points
- Connects to Dexter package modules: dex.utils, dex.utils.Exceptions.

## Risks
- CLI option changes can silently break lit RUN lines and user-facing invocation contracts.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
- Contains or supports Python unittest execution paths.
