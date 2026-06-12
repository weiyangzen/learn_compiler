# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/None/ScriptInterpreterNone.cpp

## Purpose
Implements the null script interpreter plugin.

## Important APIs and Data Structures
Key items are `no_interpreter_err_msg`, `ExecuteOneLine`, `ExecuteInterpreterLoop`, `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginDescriptionStatic`.

## Control Flow
Construction initializes the base `ScriptInterpreter` with `eScriptLanguageNone`. Execution requests write the fixed unavailable-interpreter message to the debugger async error stream and fail. Plugin lifecycle registers/unregisters the factory with `PluginManager`.

## Dependencies
Depends on `Debugger`, `PluginManager`, `Stream`, `StringList`, and LLDB script-language enums.

## Integration Points
Provides the fallback script interpreter used when LLDB is built without Python/Lua or when scripting language is explicitly none.

## Risks
The diagnostic always says LLDB was built without scripting language support, which may be less precise if a user selected `none` explicitly. The code ignores `CommandReturnObject` for one-line execution and writes to async error stream instead.

## Test/Build Signals
Tests should verify plugin registration, returned language, error-stream text, and `false` return from `ExecuteOneLine`.
