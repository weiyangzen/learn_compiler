# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CPlusPlus/CPPLanguageRuntime.h

## Purpose
Declares LLDB's C++ `LanguageRuntime` implementation and its runtime-facing API surface.

## Important APIs and Data Structures
`CPPLanguageRuntime` derives from `LanguageRuntime`. It declares `LibCppStdFunctionCallableCase`, `LibCppStdFunctionCallableInfo`, static plugin lifecycle functions, `CreateInstance`, `Get`, object-description overrides, trampoline stepping, runtime value filtering, runtime thunk detection, vtable and dynamic type APIs, dynamic type fixups, exception breakpoint handling, and exception-object recovery. Private state includes a callable lookup cache, a C++ exception breakpoint, and an `ItaniumABIRuntime`.

## Control flow
LLDB obtains the runtime through `process.GetLanguageRuntime(eLanguageTypeC_plus_plus)` or the static `Get` helper. Runtime requests then flow through the virtual `LanguageRuntime` interface, with ABI-specific work delegated to `m_itanium_runtime`.

## Dependencies
The header depends on `LanguageRuntime`, `PluginInterface`, LLVM `StringMap`, `ItaniumABIRuntime`, and LLDB abstractions for process, breakpoints, symbols, addresses, values, streams, and thread plans.

## Integration points
The class is the C++ runtime implementation registered with the plugin manager. It bridges LLDB's generic dynamic-value, stepping, exception, and command infrastructure to C++/Itanium behavior.

## Risks
The API currently centralizes C++ runtime behavior behind an Itanium ABI helper, so non-Itanium ABIs would require new delegation or conditional behavior. The callable lookup cache stores symbol/address-derived data that can become stale if modules are reloaded in unusual sessions.

## Test/Build Signals
Header-level coverage is provided by compiling all C++ runtime users. Behavioral tests should cover language runtime retrieval, vtable info, dynamic type fixups for pointers/references, exception breakpoint APIs, and `std::function` callable discovery.
