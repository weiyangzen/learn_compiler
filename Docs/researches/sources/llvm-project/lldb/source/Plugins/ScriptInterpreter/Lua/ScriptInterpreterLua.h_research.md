# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Lua/ScriptInterpreterLua.h

## Purpose
Declares LLDB's Lua `ScriptInterpreter` plugin and its breakpoint/watchpoint command data.

## Important APIs and Data Structures
Important APIs include `ExecuteOneLine`, `ExecuteInterpreterLoop`, `LoadScriptingModule`, `GetInterpreterInfo`, plugin lifecycle methods, callback functions, session enter/leave, data collection for command callbacks, and breakpoint/watchpoint callback registration. It owns a `std::unique_ptr<LuaState>` and session-active flag.

## Control Flow
The debugger asks the interpreter to execute one-line code, run an interactive loop, load modules, or install stop callbacks. Callback batons store Lua command data and are later routed through static callback functions into `LuaState`.

## Dependencies
Depends on `ScriptInterpreter`, watchpoint and breakpoint option types, `StructuredDataImpl`, `Status`, and Lua state implementation.

## Integration Points
Integrates Lua scripting into LLDB's script interpreter registry, command callback system, and interactive IO handler flow.

## Risks
The class must manage Lua session globals consistently and route output/error streams correctly. Breakpoint/watchpoint callback lifetimes depend on baton ownership. Session-active state must be updated correctly to avoid stale `lldb.*` globals.

## Test/Build Signals
Build signals include plugin registration for `eScriptLanguageLua`. Tests should execute one-line commands, run/load modules, install callbacks, enter/leave sessions, and verify interpreter info.
