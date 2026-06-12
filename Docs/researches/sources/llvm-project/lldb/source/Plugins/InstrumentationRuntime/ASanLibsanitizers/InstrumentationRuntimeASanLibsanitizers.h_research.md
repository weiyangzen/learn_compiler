# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/ASanLibsanitizers/InstrumentationRuntimeASanLibsanitizers.h

## Purpose
This header declares the Libsanitizers ASan instrumentation runtime plugin.

## Important APIs/data structures
`InstrumentationRuntimeASanLibsanitizers` derives from `lldb_private::InstrumentationRuntime`. It declares static plugin lifecycle methods, creation, plugin name, runtime type, runtime library pattern matching, validation, activation/deactivation, and a breakpoint callback.

## Control flow
Instances can only be created through `CreateInstance`. LLDB uses the static lifecycle methods for plugin registration and the base class invokes private overrides during runtime discovery and activation.

## Dependencies
The header depends on LLDB's `InstrumentationRuntime` base. It uses fully qualified LLDB/private types for regular expressions, process shared pointers, and callback contexts.

## Integration points
It is included by the Libsanitizers implementation and defines the C++ interface for `Libsanitizers-ASan` runtime registration.

## Risks
The class is declared in the global namespace, unlike the ASan counterpart in `lldb_private`, so name collisions are theoretically more likely and style differs from nearby plugins. `GetType` is virtual but not marked `override`.

## Test/build signals
Compilation validates method signatures. Runtime tests should verify `GetPluginNameStatic` and `GetTypeStatic` align with registration.
