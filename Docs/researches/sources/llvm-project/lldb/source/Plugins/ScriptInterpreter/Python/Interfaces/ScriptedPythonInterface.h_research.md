# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/Interfaces/ScriptedPythonInterface.h

## Purpose
Defines the common base used by all Python scripted interfaces for object creation, method dispatch, static method calls, argument transformation, abstract-method validation, and return conversion.

## Important APIs and Data Structures
Important APIs include `GetScriptedModulePath`, `CheckAbstractMethodImplementation`, templated `CreatePluginObject`, `CallStaticMethod`, `Dispatch`, `GetStatusFromMethod`, `Transform`, `ReverseTransform`, `TransformArgs`, and `ExtractValueFromPythonObject` specializations. It stores the owning `ScriptInterpreterPythonImpl` reference and inherited script object metadata.

## Control Flow
Creation resolves Python classes in the interpreter dictionary, transforms C++ arguments to SB/Python wrappers, checks initializer arity, optionally appends the interpreter dictionary for legacy signatures, validates abstract method implementation, and stores the resulting object. Dispatch locks Python, calls methods on the stored object, transforms back reference/pointer args, and extracts typed C++ results.

## Dependencies
Depends on `lldb-python.h`, `ScriptInterpreterPythonImpl`, `SWIGPythonBridge`, Python object wrappers, `PluginManager` for registered interfaces, and the abstract interface type in `lldb/Interpreter/Interfaces`. Calls cross the C++/Python boundary under `ScriptInterpreterPythonImpl::Locker`.

## Integration Points
Integrates Python script classes with LLDB's scripted extension points through the common `ScriptedPythonInterface` dispatch and conversion layer. Registered interfaces are exposed through CLI usages and selected SB APIs where listed in the source.

## Risks
The main risks are mismatched Python method names, incorrect SB-to-private type conversion, missing GIL or interpreter locking, invalid `StructuredData` return shapes, and fallback defaults that can hide script errors until runtime.

## Test/Build Signals
Build signals are successful compilation with Python enabled and registration through `PluginManager`. Useful tests instantiate a Python class, verify abstract-method checking, exercise each dispatch method with valid and invalid return types, and confirm errors propagate as `Status` or `llvm::Error` instead of crashing.
