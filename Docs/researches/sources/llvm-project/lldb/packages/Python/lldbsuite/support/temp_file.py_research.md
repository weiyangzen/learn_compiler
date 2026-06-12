# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/support/temp_file.py

## Purpose
`temp_file.py` supplies a context manager for creating a named temporary file on disk and deleting it after use.

## Important APIs/Data Structures
`OnDiskTempFile` exposes `path`, initializes it to `None`, creates the file in `__enter__` with `tempfile.mkstemp()`, closes the descriptor immediately, and deletes `path` in `__exit__` if it exists.

## Control Flow
Entering the context creates and closes a temporary file, then returns the context object. Exiting checks for the path and removes it.

## Dependencies
It imports `os` and `tempfile`.

## Integration Points
Decorators and `dotest.py` use this helper when probing compiler capabilities and inspecting temporary object files.

## Risks
The `delete` constructor parameter is accepted but ignored, so callers cannot preserve the file through this API. If `__enter__` fails before setting `path`, `__exit__` assumptions are irrelevant because the context does not enter. External deletion is handled by the existence check.

## Test/Build Signals
Expected signals are temporary files existing during compiler probes and being removed afterward. Leaked files or missing `path` values during probes indicate problems.
