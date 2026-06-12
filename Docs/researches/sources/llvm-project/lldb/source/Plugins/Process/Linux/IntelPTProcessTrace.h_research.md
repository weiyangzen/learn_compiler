# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTProcessTrace.h

## Purpose
Defines the abstract interface shared by all Linux Intel PT process-tracing strategies.

## Important APIs/data structures
`IntelPTProcessTrace` declares optional process lifecycle hooks, state generation, thread coverage queries, per-thread start/stop, and binary data lookup. The `IntelPTProcessTraceUP` alias standardizes ownership through `std::unique_ptr`.

## Control flow
Concrete strategies implement how a process trace reacts to new or destroyed threads and how binary data is found. `TryGetBinaryData` uses a tri-state result: unsupported request as `std::nullopt`, supported-but-failed as `Error`, and supported success as a vector.

## Dependencies
The interface depends on LLDB Intel PT trace packet definitions, LLDB tid types, LLVM `Expected`/`Error`, STL `optional`, and vector storage.

## Integration points
`IntelPTCollector` stores a single `IntelPTProcessTraceUP` and uses this interface without knowing whether the trace is per-core or per-thread. The interface is also the contract referenced by `IntelPTThreadTraceCollection` comments.

## Risks
Implementations must preserve the `std::nullopt` versus error distinction for binary data routing; otherwise the collector may either hide real failures or fail to fall through to thread traces. Default empty lifecycle hooks are safe only for strategies that do not need pause/resume coordination.

## Test/build signals
Build signals come from concrete strategy classes compiling against the interface. Behavioral tests should verify collector routing across two implementations with the same request types.
