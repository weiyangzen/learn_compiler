# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/ScriptedThreadPythonInterface.cpp

## Purpose
Implements Python scripted thread dispatch.

## Important APIs and Data Structures
Key methods are `CreatePluginObject`, `GetThreadID`, `GetName`, `GetState`, `GetQueue`, `GetStopReason`, `GetStackFrames`, `GetRegisterInfo`, `GetRegisterContext`, `GetExtendedInfo`, `GetScriptedFramePluginName`, and `CreateScriptedFrameInterface`.

## Control Flow
Creation wraps execution context and args. Runtime methods dispatch to thread Python methods, validate structured returns, convert IDs/state/strings/arrays/dictionaries, and ask the interpreter for a scripted frame interface when needed.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
