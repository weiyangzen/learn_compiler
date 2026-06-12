# Research: sources/llvm-project/lldb/include/lldb/Target/LanguageRuntime.h

## Purpose
`LanguageRuntime.h` defines runtime plugin support for language-specific behavior that depends on the inferior process, such as dynamic types, object descriptions, exception breakpoints, runtime thunks, expression IR passes, runtime symbols, and special unwind plans.

## Important APIs/Data Structures
`ExceptionSearchFilter` filters breakpoint searches to modules relevant to a language runtime and can serialize/deserialize itself. `LanguageRuntime` derives from `Runtime` and `PluginInterface`. Key APIs include `FindPlugin`, `GetLanguageType`, `GetObjectDescription`, `GetVTableInfo`, `GetDynamicTypeAndAddress`, `GetConcreteType`, `CouldHaveDynamicValue`, `FixUpDynamicType`, exception breakpoint management, `CreateExceptionBreakpoint`, `GetExceptionPrecondition`, `GetExceptionObjectForThread`, `CreateExceptionResolver`, `CreateExceptionSearchFilter`, `GetTypeBitSize`, `SymbolsDidLoad`, `GetStepThroughTrampolinePlan`, `GetIRPasses`, `IsSymbolARuntimeThunk`, `LookupRuntimeSymbol`, `GetRuntimeUnwindPlan`, and `GetLanguageSpecificData`.

`VTableInfo` stores a vtable address and symbol pointer.

## Control Flow
Runtime plugins are discovered per process and language. Value inspection flows through `CouldHaveDynamicValue`, `GetDynamicTypeAndAddress`, and `FixUpDynamicType`. Exception breakpoints are built with a language-specific resolver and search filter. Static `GetRuntimeUnwindPlan` consults runtimes for special per-frame unwind plans when normal ABI plans are insufficient.

## Dependencies
The header depends on breakpoint resolvers/filters, `PluginInterface`, `Value`, `LLVMUserExpression`, `DeclVendor`, `ExecutionContextScope`, `Runtime`, `ValueObject`, LLDB public/private declarations, and `<optional>`.

## Integration Points
Language runtimes integrate with process runtime lists, dynamic value evaluation, expression parsing, exception breakpoints, object descriptions, symbol loading, thread plans, and unwinding.

## Risks
Dynamic type discovery must be fast enough for frequent value inspection and robust against invalid process memory. Exception filters must update module lists correctly. Runtime unwind plans can alter backtraces and must only apply to matching frames. `m_process` comes from the `Runtime` base and must be valid for default search-filter creation.

## Test/Build Signals
Tests should cover dynamic type extraction, object description errors, exception breakpoint creation and stop explanation, module filtering, runtime thunk detection, IR pass injection, runtime symbol lookup, and special unwind-plan selection.
