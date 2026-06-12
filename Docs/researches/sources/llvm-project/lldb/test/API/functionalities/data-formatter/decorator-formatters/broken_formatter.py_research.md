# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/decorator-formatters/broken_formatter.py

## Purpose
This Python helper supplies formatter/provider logic used by the listed LLDB data-formatter tests in `data-formatter/decorator-formatters`. It is loaded from the test command stream rather than acting as a standalone test.
It has 6 lines and sits beside these listed files: `Makefile, TestDecoratorFormatters.py, broken_formatter.py, formatters.py, main.cpp`.

## Important APIs and Data Structures
- Imports: `lldb`
- Functions/methods observed: `IgnoredSummary(valobj, _)`
- Decorators encode test gating or formatter registration details: `lldb.summary('Ignored', invalid=True)`
- LLDB/test APIs used include `lldb.summary`

## Control Flow
- The file executes when imported or when its formatter functions are called by LLDB; there is no separate command-line control path in the listed source.

## Dependencies
- Python imports establish dependencies on `lldb`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.

## Integration Points
- Loaded by LLDB as a Python formatter/helper module from a companion test in the same listed directory.

## Risks
- Formatter/provider callbacks are invoked by LLDB with `SBValue` objects; stale cached children, wrong index handling, or exceptions will surface as formatter failures rather than normal Python test errors.

## Test and Build Signals
- Harness decorators/signals: `lldb.summary('Ignored', invalid=True)`.
- Build signal is indirect: success is observed when the companion test imports this module and LLDB callback methods return valid values.
