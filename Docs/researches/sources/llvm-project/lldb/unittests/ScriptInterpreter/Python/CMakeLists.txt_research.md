# Research: sources/llvm-project/lldb/unittests/ScriptInterpreter/Python/CMakeLists.txt

## Purpose
This CMake file defines the Python script interpreter unit test target.

## Important APIs/Data Structures
It optionally calls `remove_module_flags()` for Apple local submodule visibility, selects `lldbStaticScriptInterpreterPython` or `lldbPluginScriptInterpreterPython` based on `LLDB_ENABLE_DYNAMIC_SCRIPTINTERPRETERS`, and builds `ScriptInterpreterPythonTests` from `PythonDataObjectsTests.cpp` and `PythonTestSuite.cpp`.

## Control Flow
CMake handles platform-specific Python header visibility, chooses the plugin link library, creates the test executable, and appends `Python3_RPATH` to the target build RPATH when configured.

## Dependencies
Dependencies include the Python script interpreter plugin, LLDB host support, LLVM `Support`, LLVM testing support, and Python runtime RPATH configuration.

## Integration Points
The target packages Python wrapper/object tests and their test-suite setup into LLDB's unittest build.

## Risks
Python embedding is sensitive to header visibility, runtime library paths, and static versus dynamic interpreter plugin mode. RPATH omissions can produce runtime failures after a successful build.

## Test/Build Signals
Successful build and execution signal that the Python interpreter plugin and embedded Python runtime are available for LLDB unit tests.
