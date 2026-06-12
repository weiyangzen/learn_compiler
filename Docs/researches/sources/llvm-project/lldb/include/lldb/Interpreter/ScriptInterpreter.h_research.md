# Research: sources/llvm-project/lldb/include/lldb/Interpreter/ScriptInterpreter.h

## Purpose
Defines the abstract plugin interface for LLDB script-language integration plus option classes and IO redirection helpers for script execution.

## Important APIs/Data Structures
`ScriptInterpreterLocker` is a noncopyable lock abstraction. `ExecuteScriptOptions` and `LoadScriptOptions` are fluent option containers. `ScriptInterpreterIORedirect` manages input/output/error file handles and flushing. `ScriptInterpreter` derives from `PluginInterface`, defines `ScriptReturnType`, stores debugger/script language context, and declares virtual APIs for executing script text, interpreter loops, callbacks, type scripts/synth providers, scripted processes/platforms/threads/frames, OS plugins, breakpoint/watchpoint command generation, command aliases, and plugin metadata.

## Control Flow
Debugger code obtains a concrete script interpreter plugin for a language, configures execute/load options, optionally creates IO redirection, then calls virtual execution or factory methods. Most default methods return false/null/not-implemented so language plugins can implement only supported capabilities.

## Dependencies
Depends heavily on LLDB public SB API wrappers, breakpoint/search/filter classes, threaded communication, pseudo terminals, stream files, scripted interface headers, `ScriptObject`, `SymbolContext`, `Broadcaster`, `Status`, `StructuredData`, and plugin infrastructure.

## Integration Points
This is the boundary between LLDB core and scripting plugins such as Python. It integrates command interpreter execution, breakpoint callbacks, scripted platform/process/thread/frame providers, type formatters, and SB API object exchange.

## Risks
The surface is broad and ABI-sensitive. Default no-op methods can hide missing plugin support unless callers check return statuses. IO redirection owns host resources and must flush/disconnect correctly. Script object lifetimes cross language runtimes and LLDB core objects.

## Test/Build Signals
Build signals include plugin subclasses satisfying pure virtual methods. Runtime signals are script command execution, breakpoint/watchpoint callbacks, scripted provider tests, IO redirection behavior, and plugin registration/discovery.
