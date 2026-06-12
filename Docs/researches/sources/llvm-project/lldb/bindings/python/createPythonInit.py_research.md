# Research: sources/llvm-project/lldb/bindings/python/createPythonInit.py

## Purpose
Generates `__init__.py` files for LLDB Python package subdirectories so selected module files are imported and their LLDB initialization hooks are chained.

## Important APIs/Data Structures
- Inputs: package relative directory followed by source file paths.
- Builds `__all__` from each file basename without extension.
- Emits a `__lldb_init_module(debugger, internal_dict)` function that calls submodule hooks if present.

## Control Flow
The script parses command-line arguments, computes module names, formats a Python source template with package dotted name, normalizes the output `__init__.py` path, and writes it.

## Dependencies
Uses only Python standard `os` and `sys`. It is invoked from `create_python_package` in the Python binding CMake file.

## Integration Points
Supports packaging LLDB example formatters, utilities, plugins, and platform-specific scripts into importable `lldb.*` packages.

## Risks
The generated code assumes the package lives under top-level `lldb` and that package relative paths can be converted with `/` to dots. File names must be valid module names. It overwrites the destination `__init__.py`.

## Test/Build Signals
Signals include successful post-build generation and Python import of generated packages. Runtime signal is LLDB invoking chained `__lldb_init_module` functions.
