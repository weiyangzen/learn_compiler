# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/BoundsSafety/InstrumentationRuntimeBoundsSafety.h

## Purpose
This header declares the BoundsSafety instrumentation runtime plugin class.

## Important APIs/data structures
`InstrumentationRuntimeBoundsSafety` derives from `lldb_private::InstrumentationRuntime`. It declares plugin lifecycle, creation, plugin name, runtime type, runtime library matching, runtime validation, activation/deactivation, breakpoint callback, and `MatchAllModules`.

## Control flow
The plugin manager creates instances through `CreateInstance`. The runtime discovery path invokes matching and validation; activation installs trap breakpoints and deactivation removes them. `MatchAllModules` returning true causes validation to inspect all modules instead of relying on a library-name regex.

## Dependencies
The header depends on LLDB ABI, instrumentation runtime, structured data, and private LLDB declarations.

## Integration points
This file is included by the BoundsSafety implementation and exposes the class registered under the BoundsSafety instrumentation runtime type.

## Risks
The runtime pattern is intentionally broad because matching is symbol-based, so validation must be cheap and precise enough for all modules. `GetType` is virtual but not marked `override`.

## Test/build signals
Compilation verifies override signatures. Runtime tests should confirm all-module matching detects modules containing BoundsSafety soft trap functions.
