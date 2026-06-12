# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Lua/SWIGLuaBridge.h

## Purpose
Declares the Lua SWIG bridge entry points used to invoke LLDB breakpoint and watchpoint callbacks from C++.

## Important APIs and Data Structures
Defines `lldb_private::lua::SWIGBridge` with static `LLDBSwigLuaBreakpointCallbackFunction` and `LLDBSwigLuaWatchpointCallbackFunction`. The functions receive a `lua_State *` plus LLDB shared objects and return `llvm::Expected<bool>`.

## Control Flow
`LuaState` pushes a registered Lua function on the stack and calls these bridge functions to wrap LLDB C++ objects into Lua-visible SB objects and execute the callback.

## Dependencies
Depends on LLDB forward declarations, `lua.hpp`, and LLVM errors.

## Integration Points
Integrates generated Lua bindings with handwritten Lua interpreter code without exposing the full SWIG implementation in these sources.

## Risks
The header declares only the bridge contract; mismatches with generated SWIG functions will fail at link time. Callback return conversion and Lua stack expectations must match `LuaState`.

## Test/Build Signals
Build signals include successful linkage of the Lua plugin with generated SWIG bridge symbols. Tests should invoke breakpoint/watchpoint callbacks through registered Lua functions.
