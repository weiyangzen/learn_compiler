# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/ScriptedBreakpointPythonInterface.h

## Purpose
Declares the Python adapter for scripted breakpoints and scripted breakpoint resolvers.

## Important APIs and Data Structures
Requires `__callback__` with two arguments and exposes resolver hooks, depth/help/location description, hit handling, and breakpoint binding. It derives from `ScriptedBreakpointInterface`, `ScriptedPythonInterface`, and `PluginInterface`.

## Control Flow
LLDB creates the Python object for a breakpoint, asks whether it overrides resolver behavior, calls the resolver callback for symbol contexts, and optionally queries help, search depth, hit replacement, and location descriptions.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
