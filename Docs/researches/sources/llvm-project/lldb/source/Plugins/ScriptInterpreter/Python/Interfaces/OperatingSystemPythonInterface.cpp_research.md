# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/OperatingSystemPythonInterface.cpp

## Purpose
Implements Python dispatch for operating-system plugin thread synthesis.

## Important APIs and Data Structures
Key methods are `CreatePluginObject`, `CreateThread`, `GetThreadInfo`, `GetRegisterInfo`, `GetRegisterContextForTID`, `DoesPluginReportAllThreads`, `Initialize`, and `Terminate`.

## Control Flow
Creation passes the process to Python. `create_thread`, `get_thread_info`, `get_register_data`, and `does_plugin_report_all_threads` are called through `Dispatch`, then validated as structured data. Registration advertises target process OS plugin settings.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
