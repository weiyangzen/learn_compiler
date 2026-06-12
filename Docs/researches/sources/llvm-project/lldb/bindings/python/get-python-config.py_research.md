# Research: sources/llvm-project/lldb/bindings/python/get-python-config.py

## Purpose
Reports Python-derived CMake configuration values for LLDB's Python package path, interpreter relative path, and extension suffix.

## Important APIs/Data Structures
- `relpath_nodots(path, base)` validates that a path is relative and under a base directory.
- Command-line arguments select `LLDB_PYTHON_RELATIVE_PATH`, `LLDB_PYTHON_EXE_RELATIVE_PATH`, or `LLDB_PYTHON_EXT_SUFFIX`, with optional `--stable-abi`.

## Control Flow
For package path, it computes `sysconfig.get_path("platlib")` relative to `sys.prefix`, with POSIX/Windows fallbacks. For executable path, it tries `sys.executable` and then realpath-resolved variants under `sys.prefix`. For extension suffix, it emits either stable ABI suffix or `EXT_SUFFIX`.

## Dependencies
Uses Python standard `argparse`, `os`, `sys`, and `sysconfig`. Called by top-level LLDB CMake through `execute_process` when Python support is enabled and not cross-compiling.

## Integration Points
Feeds CMake cache variables used by Python binding packaging and native extension naming.

## Risks
Fails intentionally if the interpreter executable cannot be made relative to `sys.prefix`. `sysconfig` may report paths outside prefix, forcing fallback behavior. Stable ABI suffix handling has Windows/debug special cases.

## Test/Build Signals
Signals are successful CMake configure values for `LLDB_PYTHON_RELATIVE_PATH`, `LLDB_PYTHON_EXE_RELATIVE_PATH`, and `LLDB_PYTHON_EXT_SUFFIX`, plus failure diagnostics when paths are invalid.
