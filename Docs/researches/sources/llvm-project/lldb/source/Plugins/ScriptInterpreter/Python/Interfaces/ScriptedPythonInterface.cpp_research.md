# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/ScriptedPythonInterface.cpp

## Purpose
Implements specialized Python-to-C++ extraction helpers for the common scripted Python interface base.

## Important APIs and Data Structures
Specializations convert Python lists/dicts to `StructuredData`, SBError to `Status`, SBEvent/SBStream/SBFrame/SBThread/SBSymbolContext/SBData/SBBreakpoint/SBBreakpointLocation/SBAttachInfo/SBLaunchInfo/SBMemoryRegionInfo/SBExecutionContext/SBFrameList/SBValue/SBTarget/SBValueList to private LLDB objects, plus enum extraction for `DescriptionLevel`.

## Control Flow
After `Dispatch` or `CallStaticMethod` receives a Python object, these specializations cast SWIG SB objects back to opaque private types through `ScriptInterpreterPythonImpl`, or report a `Status` error when the cast fails.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
