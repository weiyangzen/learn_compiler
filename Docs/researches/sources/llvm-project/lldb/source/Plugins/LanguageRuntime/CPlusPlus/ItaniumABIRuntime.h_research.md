# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CPlusPlus/ItaniumABIRuntime.h

## Purpose
Declares the Itanium ABI helper used by LLDB's C++ language runtime.

## Important APIs and Data Structures
`ItaniumABIRuntime` exposes `GetVTableInfo`, `GetDynamicTypeAndAddress`, `AppendExceptionBreakpointFunctions`, `AppendExceptionBreakpointFilterModules`, and `GetExceptionObjectForThread`. Private helpers manage type extraction from vtable info, vtable validation, dynamic type cache access, and cache insertion. It owns `DynamicTypeCache`, `VTableInfoCache`, `m_mutex`, and a raw `Process *`.

## Control flow
`CPPLanguageRuntime` calls public methods as ABI-specific operations are needed. Internal methods read and cache vtable-derived type information before returning it to the generic runtime.

## Dependencies
The header depends on `LanguageRuntime`, `ValueObject`, `CompilerType`, `Address`, `TypeAndOrName`, `FileSpecList`, `Target`, and thread/value shared-pointer types.

## Integration points
This class is embedded in `CPPLanguageRuntime` and provides the ABI-specific implementation behind LLDB's generic dynamic type and exception APIs.

## Risks
The class stores a non-owning `Process *`, so its lifetime must remain bound to the owning runtime/process. Cache keys are `Address` objects; correctness depends on module/address stability during a debug session.

## Test/Build Signals
Compilation validates consumers in the C++ runtime plugin. Behavioral tests should focus on vtable cache hits, dynamic type cache hits, exception breakpoint symbol sets, and exception object retrieval.
