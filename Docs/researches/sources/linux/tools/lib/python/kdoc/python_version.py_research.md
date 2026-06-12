# Research: sources/linux/tools/lib/python/kdoc/python_version.py

## Purpose
Centralizes Python minimum-version checking and, when possible, re-executes the current script under a newer Python interpreter.

## Important APIs/Data Structures
`PythonVersion` stores a parsed version tuple. Static helpers include `parse_version()`, `ver_str()`, `cmd_print()`, `get_python_version()`, `find_python()`, and `check_python()`.

## Control Flow
`check_python()` compares `sys.version_info` against a minimum tuple. If too old, it scans `PATH` for `python3.x` executables, optionally prints alternative commands, optionally exits, or calls `os.execv()` with the newest acceptable interpreter and the original script/arguments.

## Dependencies
Uses `os`, `re`, `subprocess`, `shlex`, `sys`, `glob`, and `textwrap.indent`.

## Integration Points
Documentation and tooling scripts can call this early to enforce Python requirements while keeping a smooth path on systems with multiple interpreters.

## Risks
`get_python_version()` only parses stdout, but some Python implementations historically print version to stderr. `find_python()` scans path entries directly and may include duplicates or symlinks. Re-exec changes process image, so callers must invoke it before acquiring resources.

## Test/Build Signals
Mock `sys.version_info`, `PATH`, `glob`, `subprocess.run()`, and `os.execv()` to cover supported, unsupported, no-alternative, bail-out, success-on-error, and command wrapping behavior.
