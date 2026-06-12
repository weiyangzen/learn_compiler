# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Lua/ScriptInterpreterLua.cpp

## Purpose
Implements the Lua script interpreter plugin, interactive Lua IO handler, module loading, session globals, and breakpoint/watchpoint callbacks.

## Important APIs and Data Structures
Key classes/functions are `IOHandlerLuaInterpreter`, `ExecuteOneLine`, `ExecuteInterpreterLoop`, `LoadScriptingModule`, `Initialize`, `EnterSession`, `LeaveSession`, static breakpoint/watchpoint callback functions, callback collection methods, and registration helpers.

## Control Flow
Interactive handlers redirect Lua IO, enter a debugger session, collect input until syntax is complete or `quit`, and either execute it or register it as a breakpoint/watchpoint body. One-line execution creates an IO redirect, redirects Lua stdout/stderr, runs the command, and flushes. Stop callbacks recover target/frame/breakpoint/watchpoint state, fetch the Lua interpreter, call the Lua callback, and report errors asynchronously. Session enter populates `lldb.debugger`, `target`, `process`, `thread`, and `frame`; leave clears them.

## Dependencies
Depends on `LuaState`, breakpoint/watchpoint contexts, `Debugger`, `PluginManager`, `StreamFile`, `CommandReturnObject`, `ExecutionContext`, `StringList`, `Timer`, and LLVM format helpers.

## Integration Points
Connects LLDB debugger scripting commands, interactive IO, breakpoint/watchpoint command callbacks, and the Lua runtime wrapper.

## Risks
`EnterSession` returns success without setting `m_session_is_active`, so repeated enter behavior may not match the guard's intent. `ExecuteOneLine` assumes `result` is nonnull in some error paths after IO redirect creation. Interactive code uses syntax errors containing `<eof>` to detect incomplete input, which is Lua-message dependent.

## Test/Build Signals
Tests should cover one-line success and failure, empty command handling, IO redirection failure, interactive `quit`, incomplete syntax detection, callback registration from interactive data, breakpoint/watchpoint callback results, and session globals.
