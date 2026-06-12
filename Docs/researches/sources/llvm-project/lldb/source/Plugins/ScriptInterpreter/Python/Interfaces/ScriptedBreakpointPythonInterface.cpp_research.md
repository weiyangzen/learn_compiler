# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/ScriptedBreakpointPythonInterface.cpp

## Purpose
Implements Python scripted breakpoint dispatch and plugin registration.

## Important APIs and Data Structures
Key methods are `CreatePluginObject`, `OverridesResolver`, `SetBreakpoint`, `ResolverCallback`, `GetDepth`, `GetShortHelp`, `WasHit`, `GetLocationDescription`, `Initialize`, and `Terminate`.

## Control Flow
The breakpoint and argument dictionary are passed to Python construction. Runtime calls dispatch to `overrides_resolver`, `set_breakpoint`, `__callback__`, `__get_depth__`, `get_short_help`, `was_hit`, and `get_location_description`, using safe defaults when optional calls fail.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
