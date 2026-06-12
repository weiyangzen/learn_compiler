# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/ScriptedProcessPythonInterface.cpp

## Purpose
Implements Python scripted process dispatch and plugin registration.

## Important APIs and Data Structures
Key methods are `CreatePluginObject`, `GetCapabilities`, `Attach`, `Launch`, `Resume`, `GetMemoryRegionContainingAddress`, `GetThreadsInfo`, `CreateBreakpoint`, `ReadMemoryAtAddress`, `WriteMemoryAtAddress`, `GetLoadedImages`, `GetProcessID`, `IsAlive`, `GetScriptedThreadPluginName`, `CreateScriptedThreadInterface`, `GetMetadata`, `Initialize`, and `Terminate`.

## Control Flow
Creation wraps execution context and args. Process operations dispatch to Python methods, converting SB attach/launch info, memory-region info, SBData, structured arrays/dictionaries, booleans, strings, and offsets as needed. Registration advertises process attach/launch CLI and SB APIs.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
