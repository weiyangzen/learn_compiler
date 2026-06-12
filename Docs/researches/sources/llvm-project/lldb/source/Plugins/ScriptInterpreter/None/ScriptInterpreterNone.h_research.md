# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/None/ScriptInterpreterNone.h

## Purpose
Declares a null script interpreter that reports scripting is unavailable.

## Important APIs and Data Structures
Important APIs are constructor/destructor, `ExecuteOneLine`, `ExecuteInterpreterLoop`, plugin lifecycle methods, `CreateInstance`, `GetPluginNameStatic`, and `GetPluginDescriptionStatic`.

## Control Flow
When selected, LLDB can instantiate this interpreter and route execution or loop requests to it; those requests fail with a diagnostic instead of attempting language execution.

## Dependencies
Depends on `ScriptInterpreter` and debugger/interpreter types from LLDB.

## Integration Points
Integrates no-language scripting mode with the same plugin infrastructure as Python and Lua.

## Risks
The class intentionally provides no script execution. Callers must handle `false` returns and avoid assuming callback or module-loading features exist.

## Test/Build Signals
Build signals include override compatibility and plugin registration for `eScriptLanguageNone`. Tests should verify diagnostics for one-line and loop execution.
