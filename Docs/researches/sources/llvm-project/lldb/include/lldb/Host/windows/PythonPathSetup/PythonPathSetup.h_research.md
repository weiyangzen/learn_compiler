# Research: sources/llvm-project/lldb/include/lldb/Host/windows/PythonPathSetup/PythonPathSetup.h

## Purpose
Declares Windows-specific Python runtime DLL search setup for LLDB's embedded scripting support.

## Important APIs and Data Structures
`SetupPythonRuntimeLibrary` returns `llvm::Expected<std::string>` with the resolved Python runtime library path or an error. When `LLDB_PYTHON_DLL_RELATIVE_PATH` is defined, `AddPythonDLLToSearchPath` resolves that relative directory and adds it to the DLL search path.

## Control Flow
Startup code calls the setup helper before Python initialization. Depending on `LLDB_PYTHON_RUNTIME_LIBRARY_FILENAME` and `LLDB_PYTHON_DLL_RELATIVE_PATH`, it first tests whether the Python DLL can already be loaded, optionally adds LLDB's relative DLL directory, and may test loading again before returning the resolved path.

## Dependencies
Depends on LLVM `Error`/`Expected`, Windows DLL search semantics, and build-time Python configuration macros supplied by LLDB's build.

## Integration Points
Integrates Windows host startup with `ScriptInterpreterPython` and LLDB's initialization sequence.

## Risks
Incorrect DLL path setup causes Python runtime load failures before imports are attempted. Macro combinations must preserve the documented fallback order and avoid adding nonexistent directories as successful hard requirements.

## Test/Build Signals
Signals include Windows builds with Python enabled and API/command tests that import Python modules or run scripted commands.
