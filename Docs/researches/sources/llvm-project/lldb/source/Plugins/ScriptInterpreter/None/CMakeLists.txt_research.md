# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/None/CMakeLists.txt

## Purpose
Defines the fallback `script-none` interpreter plugin target. This is the minimal script interpreter that remains available even when optional scripting backends such as Python or Lua are disabled, so LLDB can still route script-interpreter requests to a predictable diagnostic implementation.

## Important APIs and Data Structures
Uses `add_lldb_library(lldbPluginScriptInterpreterNone PLUGIN ScriptInterpreterNone.cpp ...)` and links `lldbCore` plus `lldbInterpreter`. The important build artifact is the `lldbPluginScriptInterpreterNone` plugin library, which contains only `ScriptInterpreterNone.cpp` and relies on the surrounding directory's `LLDB_PLUGIN_KIND ScriptInterpreter` property.

## Control Flow
CMake always builds this minimal interpreter so LLDB can report a clear message when scripting support is unavailable. The file has no conditional logic: once the parent `ScriptInterpreter` directory is configured, this plugin target is created, compiled, linked, and made available to normal plugin initialization.

## Dependencies
Depends on LLDB CMake plugin helpers and interpreter/core libraries. `lldbInterpreter` supplies the `ScriptInterpreter` base class and command-result interfaces, while `lldbCore` supplies debugger/plugin infrastructure needed by `ScriptInterpreterNone.cpp`.

## Integration Points
Integrates the null script interpreter into plugin discovery as the no-language fallback. The compiled source registers `script-none` for `eScriptLanguageNone`, so debugger code can ask for a script interpreter uniformly without special-casing no-language builds.

## Risks
If omitted, no-script builds may lack a registered interpreter for `eScriptLanguageNone` and produce less useful failures. If the link libraries drift from the implementation includes, failures will appear at link time rather than in this small CMake file. Because this plugin is unconditional, accidental dependency growth in `ScriptInterpreterNone.cpp` would affect all LLDB builds.

## Test/Build Signals
Build success of `lldbPluginScriptInterpreterNone` and registration in no-script configurations are the primary signals. Runtime tests should verify that selecting the none interpreter creates `ScriptInterpreterNone`, that one-line execution and interpreter-loop entry both emit the unavailable-scripting diagnostic, and that Python/Lua-disabled builds still configure and link this target.
