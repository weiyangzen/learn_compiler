# Research: sources/llvm-project/lldb/source/ValueObject/ValueObjectDynamicValue.cpp

## Purpose
Wraps another value object with runtime dynamic type/address resolution so users can inspect polymorphic C++, Objective-C, and language-runtime-provided dynamic values.

## Important APIs/Data Structures
- `ValueObjectDynamicValue::UpdateValue` drives runtime lookup through `LanguageRuntime::GetDynamicTypeAndAddress` and `FixUpDynamicType`.
- `TypeAndOrName`, `Address`, `Value`, `TypeImpl`, `ExecutionContext`, `Process`, and `Target` carry the dynamic type, address, byte order, and value data.

## Control Flow
The object updates its parent, chooses a language runtime from the parent runtime language or C++/ObjC fallback, asks for dynamic type and address, clears cached dynamic information when type or address changes, then configures `m_value` as host, load, file, or scalar data and delegates most metadata to the dynamic type when available.

## Dependencies
- Includes: "lldb/ValueObject/ValueObjectDynamicValue.h", "lldb/Core/Value.h", "lldb/Symbol/CompilerType.h", "lldb/Symbol/Type.h", "lldb/Target/ExecutionContext.h", "lldb/Target/LanguageRuntime.h", "lldb/Target/Process.h", "lldb/Target/Target.h", "lldb/Utility/DataExtractor.h", "lldb/Utility/LLDBLog.h", "lldb/Utility/Log.h", "lldb/Utility/Scalar.h".

## Integration Points
- Part of LLDB value-object/version infrastructure and consumed through normal debugger object inspection or build linkage.
- Output behavior is indirectly covered by LLDB API/unit tests and by successful LLDB library builds.

## Risks
- Runtime lookup may run target code or otherwise invalidate update points, so stale caches are explicitly reset.
- Host-address local buffers must be large enough for the dynamic type or the value becomes invalid.
- No dynamic type is represented as an invalid dynamic value so callers fall back to the static parent.

## Test/Build Signals
- Compile `lldb/source/ValueObject` or `lldbVersion` targets and run LLDB API tests that inspect variables, registers, dynamic values, synthetic children, or version output.
- No standalone test is embedded in this file; validation is through integrated LLDB builds and test suites.
