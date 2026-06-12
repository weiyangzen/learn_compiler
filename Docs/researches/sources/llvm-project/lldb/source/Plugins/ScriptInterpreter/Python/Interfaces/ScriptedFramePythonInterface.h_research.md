# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/ScriptedFramePythonInterface.h

## Purpose
Declares the Python adapter for individual scripted stack frames.

## Important APIs and Data Structures
Requires `get_id`. APIs provide frame ID, PC, symbol context, function names, inline/artificial/hidden flags, register info/context, variables, and expression-path value lookup.

## Control Flow
A scripted frame object is created from class name, execution context, args, or an existing script object. LLDB frame queries are then mapped to Python methods.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
