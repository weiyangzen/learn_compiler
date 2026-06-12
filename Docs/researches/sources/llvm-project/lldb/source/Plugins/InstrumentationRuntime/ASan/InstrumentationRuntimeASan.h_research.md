# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/ASan/InstrumentationRuntimeASan.h

## Purpose
This header declares the AddressSanitizer instrumentation runtime plugin class.

## Important APIs/data structures
`InstrumentationRuntimeASan` derives from `lldb_private::InstrumentationRuntime`. It exposes creation, initialization, termination, plugin name, runtime type, and private runtime-matching/activation methods. The callback signature matches LLDB breakpoint callbacks.

## Control flow
The plugin manager calls static lifecycle and creation methods. The base instrumentation runtime calls private overrides to match modules, validate runtime symbols, activate breakpoints, and deactivate them.

## Dependencies
The header depends on LLDB's `InstrumentationRuntime` base class and forward-declared types pulled through LLDB private headers.

## Integration points
This file is included by the ASan implementation and defines the contract for registering `AddressSanitizer` as an LLDB instrumentation runtime.

## Risks
`GetType` is declared virtual but not marked `override`, so signature drift against the base class would be less obvious than other overrides. The constructor is private, enforcing creation through `CreateInstance`.

## Test/build signals
Compilation confirms the base-class interface still matches. Runtime plugin tests should check that the static type maps to `eInstrumentationRuntimeTypeAddressSanitizer`.
