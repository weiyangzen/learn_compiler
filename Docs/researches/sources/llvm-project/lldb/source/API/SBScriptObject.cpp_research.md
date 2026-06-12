# Research: sources/llvm-project/lldb/source/API/SBScriptObject.cpp

## Purpose
`SBScriptObject.cpp` implements a public wrapper for script-language object pointers used by LLDB scripting integrations.

## Important APIs/data structures
`SBScriptObject` owns a `lldb_private::ScriptObject` in `m_opaque_up`. APIs include construction from raw script pointer plus language, copy/assignment, inequality, validity, `GetPointer`, `GetLanguage`, `ref`, and `get`.

## Control flow
Construction wraps a `ScriptObjectPtr` and `ScriptLanguage`. Copy and assignment clone the internal object. Validity requires both an allocated wrapper and a truthy `ScriptObject`. `GetPointer` returns a non-const `void *` view of the internal pointer; `GetLanguage` returns none when invalid. `ref()` lazily creates an empty script object.

## Dependencies
Dependencies include `ScriptObject`, `ScriptObjectPtr`, script language enums, `Utils::clone`, assertions, and instrumentation.

## Integration points
`SBScriptObject` is used by `SBStructuredData` conversion from script objects and by `SBProcess::GetScriptedImplementation` for scripted processes.

## Risks
The raw script pointer lifetime is managed outside this wrapper. `GetPointer` uses `const_cast`, so callers can mutate through a pointer that originated as const. `ref() const` asserts if no internal object exists.

## Test/build signals
Tests should cover valid/invalid script objects, language round-trip, copy/assignment cloning, structured-data conversion, and scripted-process implementation access. Build signals include `ScriptObject` constructor or pointer API changes.
