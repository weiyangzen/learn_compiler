# Research: sources/llvm-project/lldb/unittests/ScriptInterpreter/Lua/CMakeLists.txt

## Purpose
This CMake file defines the Lua script interpreter unit test target.

## Important APIs/Data Structures
It selects `lldbStaticScriptInterpreterLua` when `LLDB_ENABLE_DYNAMIC_SCRIPTINTERPRETERS` is enabled, otherwise `lldbPluginScriptInterpreterLua`. `add_lldb_unittest` builds `ScriptInterpreterLuaTests` from `LuaTests.cpp` and `ScriptInterpreterTests.cpp`.

## Control Flow
CMake chooses the correct Lua plugin library for the build mode, then links the test target against LLDB host support, the Lua interpreter plugin, `lldbPluginPlatformLinux`, LLVM `Support`, and `LLVMTestingSupport`.

## Dependencies
Dependencies include the Lua script interpreter plugin, Linux platform plugin, LLDB host support, and LLVM testing support.

## Integration Points
The target packages low-level `LuaState` tests and higher-level `ScriptInterpreterLua` command execution tests into the LLDB unittest build.

## Risks
The target depends on platform setup through `lldbPluginPlatformLinux`; non-Linux host assumptions are simulated in the tests but plugin availability still matters.

## Test/Build Signals
Successful build signals that the Lua interpreter plugin is linkable in the selected static/dynamic mode; passing tests validate basic Lua execution and error reporting.
