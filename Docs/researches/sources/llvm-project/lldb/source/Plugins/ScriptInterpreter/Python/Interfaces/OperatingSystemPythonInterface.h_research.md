# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/OperatingSystemPythonInterface.h

## Purpose
Declares the Python adapter for LLDB operating-system plugins that synthesize thread state.

## Important APIs and Data Structures
`OperatingSystemPythonInterface` virtually inherits `OperatingSystemInterface` and `ScriptedThreadPythonInterface`, and registers as a `PluginInterface`. Required abstract method is `get_thread_info`. APIs include `CreateThread`, `GetThreadInfo`, `GetRegisterInfo`, `GetRegisterContextForTID`, and `DoesPluginReportAllThreads`.

## Control Flow
The OS plugin object is created with the process SB wrapper. LLDB then calls methods to enumerate thread dictionaries, create thread data for a TID/context, reuse thread register metadata, fetch per-TID register bytes, and query whether the plugin reports all threads.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
