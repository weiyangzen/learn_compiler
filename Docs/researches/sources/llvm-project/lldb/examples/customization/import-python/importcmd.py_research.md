# Research: sources/llvm-project/lldb/examples/customization/import-python/importcmd.py

## Purpose
Provides an obsolete LLDB Python command that imports a Python module by full path or module name.

## Important APIs/Data Structures
- `check_has_dir_in_path` and `ensure_has_dir_in_path` manage `sys.path` entries.
- `do_import(debugger, modname)` strips `.py`/`.pyc` suffixes and issues `script import` through LLDB.
- `pyimport_cmd` is the LLDB command callback.

## Control Flow
`pyimport_cmd` warns that the feature is obsolete, rejects empty input, determines whether the argument includes a directory separator, ensures the directory or current directory is in `sys.path`, and imports the module via `debugger.HandleCommand`.

## Dependencies
Uses Python `sys`, `os`, and `lldb`. Requires an LLDB debugger object for command execution.

## Integration Points
Meant to be loaded as an LLDB customization command; superseded by native `command script import`.

## Risks
It appends paths to global `sys.path` and does not sanitize module names before command construction. It checks path membership before absolutizing in one helper pairing, so equivalent paths may be duplicated.

## Test/Build Signals
Runtime signals include importing a module by name or path inside LLDB and seeing the obsolete-feature warning. Empty input should return `no module path given`.
