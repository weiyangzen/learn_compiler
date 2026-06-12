# Research: sources/llvm-project/lldb/source/Host/windows/PythonPathSetup/CMakeLists.txt

## Purpose
Defines the Windows-specific static `lldbHostPythonPathSetup` library used to locate or configure the Python runtime DLL path at build/runtime boundaries.

## Important APIs/Data Structures
The CMake file calls `add_lldb_library(lldbHostPythonPathSetup STATIC PythonPathSetup.cpp)` and conditionally adds private compile definitions `LLDB_PYTHON_DLL_RELATIVE_PATH` and `LLDB_PYTHON_RUNTIME_LIBRARY_FILENAME`.

## Control Flow
CMake always builds the static library from `PythonPathSetup.cpp`. If the corresponding CMake variables are defined, it injects string-valued macros into the target so the C++ implementation can add a DLL search path or load a specific Python runtime filename.

## Dependencies
Depends on LLDB's `add_lldb_library` CMake helper and the optional cache/configuration variables for Python DLL layout.

## Integration Points
Feeds compile-time configuration into `PythonPathSetup.cpp`, which is consumed by Windows LLDB startup code that needs Python runtime discovery.

## Risks
Incorrect relative path or runtime filename values become compiled constants and can cause runtime Python loading failures. Because definitions are private, downstream targets must use the library API rather than expecting macros.

## Test/Build Signals
Build signals are target creation and compile definitions in generated build files. Tests should cover configurations with neither macro, only relative path, only runtime filename, and both enabled.
