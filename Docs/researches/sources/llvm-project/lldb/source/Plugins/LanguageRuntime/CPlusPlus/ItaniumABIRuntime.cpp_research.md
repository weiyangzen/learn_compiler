# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CPlusPlus/ItaniumABIRuntime.cpp

## Purpose
Implements Itanium C++ ABI-specific services for LLDB: vtable discovery, dynamic type lookup, object address adjustment through `offset_to_top`, C++ exception breakpoint symbol selection, Apple module filtering for exception breakpoints, and current exception object extraction.

## Important APIs and Data Structures
Important functions are `GetVTableInfo`, `GetTypeInfo`, `GetDynamicTypeAndAddress`, `TypeHasVTable`, `AppendExceptionBreakpointFunctions`, `AppendExceptionBreakpointFilterModules`, and `GetExceptionObjectForThread`. Caches include `m_vtable_info_map` and `m_dynamic_type_map`, guarded by `m_mutex`. The demangled vtable prefix is `vtable for `.

## Control flow
`GetVTableInfo` optionally validates that the static type is a polymorphic class, obtains the object address, reads the vtable pointer, fixes target-specific data address bits, resolves the address to a section and symbol, and caches matching vtable symbols. `GetTypeInfo` strips the vtable prefix, looks up the corresponding C++ class type first in the vtable module and then target-wide, and caches the result. `GetDynamicTypeAndAddress` computes the dynamic object base by reading `offset_to_top` two pointers before the vtable address point.

## Dependencies
The file depends on process memory access, target address resolution, symbol contexts, `TypeSystemClang`, module type lookup, `FunctionCaller`, scratch Clang type systems, expression execution, and LLDB logging.

## Integration points
`CPPLanguageRuntime` delegates vtable, dynamic type, exception breakpoint, and exception object work to this helper. The exception-object path calls `__cxa_current_exception_type` and builds a `ValueObject` from inferred inferior-sized pointer data.

## Risks
The implementation assumes Itanium ABI vtable layout and demangled vtable symbol names. Type lookup can be ambiguous and falls back to a best C++ class match. Exception object recovery calls code in the target and is gated by `SafeToCallFunctions`, but remains sensitive to target state and ABI details.

## Test/Build Signals
Tests should cover successful and failing `GetVTableInfo`, dynamic type discovery with inheritance, pointer/reference fixups through the caller, Apple exception module filtering, throw/catch function name lists, and exception object recovery when `__cxa_current_exception_type` is available.
