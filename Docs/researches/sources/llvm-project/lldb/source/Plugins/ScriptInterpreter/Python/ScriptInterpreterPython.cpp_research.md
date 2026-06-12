# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/ScriptInterpreterPython.cpp

## Purpose

`ScriptInterpreterPython.cpp` implements LLDB's Python script interpreter plugin. It initializes embedded Python, registers the `_lldb` SWIG module, manages per-debugger Python sessions, executes user code, connects Python callbacks to LLDB breakpoint/watchpoint/formatter/scripted-command infrastructure, and creates Python-backed scripted interfaces.

## Important APIs/data structures

- `LLDB_PLUGIN_DEFINE(ScriptInterpreterPython)` declares the plugin.
- `InitializePythonRAII` initializes Python, registers built-in modules, handles embedded Python home, preserves signal behavior, and releases or saves the GIL on exit.
- `RestoreSignalHandlerScope` preserves signal handlers around Python SIGINT setup on non-Windows platforms.
- `ScriptInterpreterPython::Initialize()`, `Terminate()`, `GetPythonDir()`, and shared-library path helpers implement plugin-level setup.
- `ScriptInterpreterPythonImpl::Locker` manages the GIL plus optional session setup and teardown.
- `ScriptInterpreterPythonImpl` implements execution methods, callback generation, object creation, scripted-interface factories, module loading, command completion, and formatter/synthetic-provider hooks.
- `SynchronicityHandler` temporarily changes debugger asynchronous execution behavior for scripted commands.

## Control flow

Plugin initialization registers `_lldb` and optional readline built-ins before Python starts, initializes Python without installing default signal handlers, calls the SWIG init function, configures `sys.path`, imports LLDB's embedded interpreter helpers, and installs a Python SIGINT handler while restoring the host process handler.

Each interpreter instance creates a debugger-specific dictionary named from the debugger instance, imports core LLDB Python modules, configures pydoc paging, and records the debugger unique ID. `EnterSession()` sets `lldb.debugger`, `lldb.target`, `lldb.process`, `lldb.thread`, and `lldb.frame` globals when requested, redirects Python stdio through LLDB files, and marks the session active. `LeaveSession()` clears those globals and restores saved stdio.

Code execution flows through `ExecuteOneLine()`, `ExecuteOneLineWithReturn()`, or `ExecuteMultipleLines()`. These create optional IO redirection, acquire the GIL via `Locker`, initialize the session, find global and session dictionaries, and execute via embedded `run_one_line` or `PythonDataObjects` run helpers. Return values are parsed according to `ScriptReturnType`.

Breakpoint and watchpoint command setup collects user text, generates wrapper functions/classes, exports them into the interpreter, stores callback data in command batons, and later dispatches through `BreakpointCallbackFunction()` or `WatchpointCallbackFunction()` into SWIG bridge callbacks.

Scripted providers, commands, formatters, recognizers, OS plugins, and scripted process/thread/frame interfaces are created by acquiring the GIL, resolving Python implementors, and delegating to `SWIGBridge` or language-specific interface classes.

Module loading normalizes paths, extends `sys.path`, handles package-like module names, imports or reloads modules, calls module init hooks, and optionally calls new-target hooks.

## Dependencies

- Local Python plugin headers: `lldb-python.h`, `PythonDataObjects.h`, `PythonReadline.h`, `SWIGPythonBridge.h`, `ScriptInterpreterPythonImpl.h`, and Python interface headers.
- LLDB subsystems: debugger, plugin manager, command interpreter, breakpoints, watchpoints, targets, threads, value objects, scripted interfaces, IO handlers, host filesystem, host info, pipes, streams, and logging.
- Python C API for initialization, GIL, module import, signal/interrupt handling, and object calls.
- LLVM support for errors, string refs, path manipulation, file system helpers, format adapters, and timers.

## Integration points

- Registered as the `script-python` plugin with `PluginManager`.
- `_lldb` SWIG module is registered as a Python built-in through `PyImport_AppendInittab`.
- `PythonReadline` integrates as Python's `readline` built-in in Linux libedit builds.
- LLDB breakpoint/watchpoint command systems store Python callback batons produced here.
- Type formatter, synthetic provider, frame recognizer, scripted command, scripted process, and OS plugin subsystems call through this implementation.
- `HostInfo::SetSharedLibraryDirectoryHelper()` can redirect shared-library lookup to LLDB's library directory.
- `ScriptInterpreterPythonInterfaces` are initialized and used to create Python-backed scripted interfaces.

## Risks

- Python initialization is process-global. The RAII guard must coexist with external embedders and avoid double finalization; this file intentionally never calls `Py_Finalize()`.
- GIL and session lifetimes are delicate. The code warns that IO redirect scope must end before joining read threads because Python stdio uses the same handles.
- Some Python errors are printed and cleared when `maskout_errors` is set, which can obscure failures.
- Module loading uses string-generated Python statements and path manipulation; unescaped or unusual paths can break imports.
- Interrupt behavior differs by platform and compile-time macro. Nonstandard thread state can make asynchronous exception injection unreliable.
- Generated callback wrappers depend on indentation, function signatures, and session dictionary synchronization.

## Test/build signals

- Build signals include Python C API compatibility, SWIG `_lldb` initializer presence, platform signal APIs, and scripted-interface class availability.
- Startup tests should verify Python initialization, `_lldb` import, `sys.path` setup, `lldb.embedded_interpreter` import, and plugin registration.
- Execution tests should cover one-line commands, expression returns for each `ScriptReturnType`, multi-line scripts, IO redirection, and masked versus unmasked errors.
- Integration tests should cover breakpoint/watchpoint callbacks, scripted commands, completions, module loading with target hooks, formatter summaries, synthetic providers, frame recognizers, and interrupt handling.
