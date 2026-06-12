# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Lua/CMakeLists.txt

## Purpose
Defines Lua script interpreter plugin targets for static and dynamic interpreter configurations.

## Important APIs and Data Structures
Defines `lua_plugin_sources` as `LuaState.cpp` and `ScriptInterpreterLua.cpp`. In dynamic mode it creates shared `lldbPluginScriptInterpreterLua` linked to `liblldb` and a static `lldbStaticScriptInterpreterLua` for tests. In non-dynamic mode it creates a normal plugin target. It adds Lua include directories and calls `add_lua_wrapper` in dynamic mode.

## Control Flow
CMake branches on `LLDB_ENABLE_DYNAMIC_SCRIPTINTERPRETERS`, selecting either runtime-loadable shared plugin plus test static library, or direct plugin linkage.

## Dependencies
Depends on Lua libraries/includes, LLDB core/interpreter libraries, `liblldb` re-exports for dynamic plugins, and LLDB CMake helpers.

## Integration Points
Integrates the Lua interpreter backend into LLDB's plugin system and unit-test build model.

## Risks
Dynamic mode relies on private LLDB symbols being re-exported by `liblldb`; changes to symbol visibility or RTTI can break runtime loading. Static and shared variants must compile the same source list to avoid behavior divergence.

## Test/Build Signals
Build signals include successful Lua include detection, plugin/shared library creation, wrapper generation, and static test target linkage.
