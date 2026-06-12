# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/CMakeLists.txt

## Purpose
Configures script interpreter plugin subdirectories.

## Important APIs and Data Structures
Sets `LLDB_PLUGIN_KIND` to `ScriptInterpreter`, always adds `None`, conditionally adds `Python` under `LLDB_ENABLE_PYTHON`, and conditionally adds `Lua` under `LLDB_ENABLE_LUA`.

## Control Flow
CMake chooses which scripting backends are compiled based on build flags. The `None` backend is always present as a fallback.

## Dependencies
Depends on LLDB's plugin CMake infrastructure and build options for Python and Lua.

## Integration Points
Integrates script interpreter backends into the global plugin build and determines which script languages LLDB can register.

## Risks
Incorrect conditionals can produce a build with missing language support or without the fallback interpreter. Backend directories must preserve the script-interpreter plugin kind.

## Test/Build Signals
Configuration should always build `script-none`; Python and Lua plugin targets should appear only when their enable flags are set.
