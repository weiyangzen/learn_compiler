# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Lua/LuaState.h

## Purpose
Declares `LuaState`, a thin RAII wrapper around `lua_State` plus LLDB-specific callback and I/O helpers.

## Important APIs and Data Structures
Important APIs are `Run`, `RegisterBreakpointCallback`, `CallBreakpointCallback`, `RegisterWatchpointCallback`, `CallWatchpointCallback`, `LoadModule`, `CheckSyntax`, and `ChangeIO`. It declares external `luaopen_lldb` for the SWIG Lua module.

## Control Flow
The interpreter constructs a Lua state, loads standard libraries and LLDB bindings, runs scripts, registers callback functions in the Lua registry keyed by baton pointers, and later calls those functions from breakpoint/watchpoint stop handling.

## Dependencies
Depends on `StructuredDataImpl`, LLDB ids, LLVM string refs/errors, and `lua.hpp`.

## Integration Points
Integrates Lua script execution with `ScriptInterpreterLua` and SWIG bridge callback functions.

## Risks
The class owns a raw `lua_State *` and assumes successful allocation. Callback registry keys are baton pointers, so baton lifetime must be stable. I/O redirection operates on Lua file handles and must match Lua runtime expectations.

## Test/Build Signals
Build signals include Lua headers and `luaopen_lldb` availability. Tests should run code, check syntax errors, load valid/invalid modules, redirect IO, and register/call breakpoint and watchpoint callbacks.
