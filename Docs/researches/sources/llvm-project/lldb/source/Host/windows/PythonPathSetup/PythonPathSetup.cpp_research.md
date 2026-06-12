# Research: sources/llvm-project/lldb/source/Host/windows/PythonPathSetup/PythonPathSetup.cpp

## Purpose
Implements Windows Python runtime discovery for LLDB by optionally adding a configured DLL directory to the process search path and/or locating the loaded Python runtime library.

## Important APIs/Data Structures
Key helpers are `GetModulePath`, `GetPathToExecutable`, `AddPythonDLLToSearchPath`, `GetPythonDLLPath`, and `SetupPythonRuntimeLibrary`. Behavior is compiled around `LLDB_PYTHON_DLL_RELATIVE_PATH` and `LLDB_PYTHON_RUNTIME_LIBRARY_FILENAME`.

## Control Flow
`GetModulePath` grows a wide buffer up to `PATHCCH_MAX_CCH`, calls `GetModuleFileNameW`, and converts to UTF-8. If a relative DLL path is configured, `AddPythonDLLToSearchPath` starts from the executable directory, appends the relative path, makes it absolute, widens it, verifies existence, and calls `SetDllDirectoryW`. If a runtime filename is configured, `GetPythonDLLPath` loads that library by name, resolves its module path, frees it, and returns the path. `SetupPythonRuntimeLibrary` first tries direct runtime lookup, then optional search-path setup, and returns either the path, an empty string, or an error.

## Dependencies
Depends on Windows module and DLL search APIs, PathCch limits, LLVM Windows support, UTF conversion, filesystem, and path utilities.

## Integration Points
Used during Windows LLDB initialization when embedded Python must be discoverable despite nonstandard install layouts.

## Risks
`SetDllDirectoryW` changes process-wide DLL search behavior. `LoadLibraryW` can execute loader side effects. Runtime behavior is entirely controlled by compile-time macros, so packaging mistakes surface only at runtime. Path widening or module path conversion failures return generic failure.

## Test/Build Signals
Tests should cover macro combinations, nonexistent relative directories, successful DLL path addition, direct runtime loading, and error messages. Build signals are compile definitions from the adjacent CMake file and Windows SDK path APIs.
