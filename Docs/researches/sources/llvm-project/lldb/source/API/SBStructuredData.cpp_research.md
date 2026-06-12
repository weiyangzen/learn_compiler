# Research: sources/llvm-project/lldb/source/API/SBStructuredData.cpp

## Purpose
`SBStructuredData.cpp` implements the public wrapper for LLDB structured data values. It supports JSON parsing/serialization, dictionary and array navigation, scalar getters/setters, key enumeration, event-backed data, and script-object conversion.

## Important APIs/data structures
`SBStructuredData` owns `StructuredDataImpl` in `m_impl_up`. Constructors support empty data, copy, script object plus debugger, event, and internal implementation. APIs include `SetFromJSON`, validity, `Clear`, `GetAsJSON`, `GetDescription`, type/size, `GetKeys`, key/index access, integer/float/bool/string/generic getters, key/value setters, scalar setters, and `CopyImpl`.

## Control flow
Script-object construction asks the debugger's script interpreter to convert a script object to structured data and only installs a valid result. JSON parsing uses `StructuredData::ParseJSON`, installs the parsed object, and reports invalid syntax for missing, invalid, or generic top-level objects. `GetKeys` requires a dictionary, obtains its keys array, and appends string keys to `SBStringList`. Navigation methods create new `SBStructuredData` wrappers around selected object pointers. Scalar methods delegate to `StructuredDataImpl`.

## Dependencies
Dependencies include `StructuredDataImpl`, `StructuredData`, `ScriptInterpreter`, `Debugger`, `Event`, `StructuredDataPlugin`, `SBScriptObject`, `SBDebugger`, `SBStream`, `SBStringList`, `SBError`, and instrumentation.

## Integration points
Structured data is used for process events, launch scripted-process dictionaries, language-specific frame data, instruction annotations, plugin data, and script interop.

## Risks
`SetFromJSON(const char *)` calls `SBStream::Print(json)`, so null JSON input is risky. `GetKeys` asserts internal type consistency after checking dictionary type. Generic script values expose raw script pointers. Copy assignment assumes both implementations exist.

## Test/build signals
Tests should cover JSON success/failure, serialization, dictionary key enumeration, array indexing, scalar getters/setters, script-object conversion, event-backed structured data, generic values, and invalid-type fallbacks. Build signals include `StructuredDataImpl`, script interpreter, or event data API changes.
