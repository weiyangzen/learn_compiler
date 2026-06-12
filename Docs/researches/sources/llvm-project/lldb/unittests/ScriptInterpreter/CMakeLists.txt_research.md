# Research: sources/llvm-project/lldb/unittests/ScriptInterpreter/CMakeLists.txt

## Purpose
This CMake file conditionally includes script interpreter unit test subdirectories.

## Important APIs/Data Structures
It checks `LLDB_ENABLE_PYTHON` and `LLDB_ENABLE_LUA`, then adds the `Python` and `Lua` subdirectories respectively.

## Control Flow
Configuration-time feature flags determine which interpreter test targets participate in the build.

## Dependencies
Dependencies are the LLDB build options controlling Python and Lua support.

## Integration Points
This file is the parent gate for all script interpreter unit tests, preventing disabled interpreter tests from being configured.

## Risks
If a feature flag is mis-set, tests may silently be omitted or included without required interpreter dependencies.

## Test/Build Signals
The presence of `ScriptInterpreterPythonTests` or `ScriptInterpreterLuaTests` in the generated build indicates the corresponding feature flag was enabled.
