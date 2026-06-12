# Research: sources/llvm-project/lldb/bindings/python/lldb-python

## Purpose
Acts as a launcher that runs the Python interpreter associated with the built LLDB and configures `PYTHONPATH` for LLDB Python modules.

## Important APIs/Data Structures
- Locates sibling `lldb` executable.
- Runs `lldb -l python -print-script-interpreter-info` and parses JSON keys `lldb-pythonpath` and `executable`.
- Prepends LLDB's Python path to `PYTHONPATH`.

## Control Flow
The script invokes LLDB, decodes the interpreter info JSON, adjusts the environment, and replaces itself with the reported Python executable using `os.execl`, forwarding all user arguments.

## Dependencies
Uses Python standard `subprocess`, `os`, `sys`, and `json`. Requires a working sibling `lldb` binary with Python script interpreter support.

## Integration Points
Copied to the runtime output directory by the Python binding CMake file on non-Windows builds. It gives users a Python executable context that can import the just-built LLDB module.

## Risks
Fails if sibling `lldb` is missing, cannot load Python, emits invalid JSON, or reports stale paths. It fully replaces the process, so setup must be correct before `execl`.

## Test/Build Signals
Signals include the copied `lldb-python` runtime wrapper and successful execution of `lldb-python -c 'import lldb'` in a configured build.
