# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/ScriptedProcessPythonInterface.h

## Purpose
Declares the Python adapter for scripted processes.

## Important APIs and Data Structures
Requires `read_memory_at_address`, `is_alive`, and `get_scripted_thread_plugin`. APIs cover capabilities, attach/launch/resume, memory regions, thread info, breakpoint creation, memory read/write, loaded images, PID, alive state, thread plugin name, metadata, and creation of scripted thread interfaces.

## Control Flow
`ScriptedProcess` calls these methods through the interface to emulate process state and to create Python-backed scripted thread adapters.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
