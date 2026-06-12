# Research: sources/llvm-project/lldb/include/lldb/Interpreter/ScriptObject.h

## Purpose
Defines a lightweight wrapper for script-language object handles returned through LLDB structured data.

## Important APIs/Data Structures
`ScriptObject` owns a `StructuredData::GenericSP`, exposes boolean validity, `GetObject`, and equality comparison.

## Control Flow
Script interpreter implementations wrap language-specific handles in `StructuredData::Generic` and pass them through `ScriptObject`. Consumers test validity, retrieve the generic object, and compare wrappers when needed.

## Dependencies
Depends on `StructuredData.h` and LLDB private declarations.

## Integration Points
Used by scripted interfaces to carry opaque language objects across LLDB core APIs without exposing the language runtime type.

## Risks
It is intentionally thin, so lifetime and type safety depend on the underlying `StructuredData::Generic` payload. Equality is pointer/object based and should not be mistaken for language-level equality.

## Test/Build Signals
Build signals are scripted interface code compiling against the wrapper. Runtime signals are successful creation and reuse of scripted provider objects.
