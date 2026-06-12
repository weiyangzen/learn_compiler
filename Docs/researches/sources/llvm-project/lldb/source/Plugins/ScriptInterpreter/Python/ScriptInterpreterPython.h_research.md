# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/ScriptInterpreterPython.h

## Purpose

`ScriptInterpreterPython.h` declares the abstract Python script interpreter plugin class shared by the concrete implementation. It provides the plugin-facing interface, per-breakpoint Python command data type, Python resource path helpers, and multiline IO handler delegation base.

## Important APIs/data structures

- `ScriptInterpreterPython` derives from `ScriptInterpreter` and `IOHandlerDelegateMultiline`.
- `CommandDataPython` derives from `BreakpointOptions::CommandData`, sets the script language to Python, and stores optional extra arguments in `StructuredDataImpl`.
- `GetInterpreterInfo()` returns structured metadata about the interpreter.
- Static plugin APIs include `Initialize()`, `Terminate()`, `GetPluginNameStatic()`, `GetPluginDescriptionStatic()`, `GetPythonDir()`, and `SharedLibraryDirectoryHelper()`.
- Protected helpers `ComputePythonDirForApple()` and `ComputePythonDir()` compute LLDB's Python support directory from the shared-library directory.

## Control flow

Construction initializes the base `ScriptInterpreter` with `eScriptLanguagePython` and configures multiline IO collection to terminate on `DONE`. Concrete behavior is implemented in `ScriptInterpreterPythonImpl`, but plugin registration and Python directory computation are exposed here.

`CommandDataPython` is attached to breakpoint command batons so callback execution can later recover the original user source, generated Python source, language, and optional extra arguments.

## Dependencies

- LLDB breakpoint, IO handler, structured data, script interpreter, and private forward declarations.
- Standard library memory, string, and vector support.
- Concrete implementation in `ScriptInterpreterPython.cpp` and `ScriptInterpreterPythonImpl.h`.

## Integration points

- `PluginManager` registers the plugin through the static methods declared here.
- Breakpoint command callbacks use `CommandDataPython` to preserve Python-specific callback state.
- Host shared-library path discovery calls `SharedLibraryDirectoryHelper()` and `GetPythonDir()` to locate LLDB Python resources.
- The multiline IO handler path uses the inherited `IOHandlerDelegateMultiline` behavior with the `DONE` terminator.

## Risks

- `CommandDataPython` embeds `StructuredDataImpl` for extra args; incorrect serialization or lifetime handling affects breakpoint callback replay.
- Python directory calculation is platform-sensitive and depends on install layout macros used by the implementation.
- The base class intentionally exposes only common behavior; callers needing concrete Python behavior must obtain `ScriptInterpreterPythonImpl`.

## Test/build signals

- Build failures indicate mismatches with `ScriptInterpreter`, `IOHandlerDelegateMultiline`, or `BreakpointOptions::CommandData` interfaces.
- Plugin registration tests should see the `script-python` plugin and Python language.
- Breakpoint command serialization/deserialization tests should preserve `CommandDataPython` state and extra args.
- Install-layout tests should validate `GetPythonDir()` on Apple framework and non-Apple layouts.
