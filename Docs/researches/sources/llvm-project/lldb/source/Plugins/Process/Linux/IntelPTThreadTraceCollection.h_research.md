# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTThreadTraceCollection.h

## Purpose
Declares the container that manages a group of thread-specific Intel PT traces.

## Important APIs/data structures
`IntelPTThreadTraceCollection` owns a `DenseMap` from tid to `IntelPTSingleBufferTrace` and a total buffer-size counter. Public methods cover clear, membership, total size, iteration, lookup, trace start/stop, count, and binary data dispatch.

## Control flow
The header establishes a collection API that can be used directly by the collector for explicit thread tracing or embedded in a process-trace strategy. Iteration passes mutable trace references to callbacks, allowing state construction or lifecycle actions.

## Dependencies
The class depends on `IntelPTSingleBufferTrace`, LLDB tid types, LLVM containers and expected values, STL callbacks, vectors, and optional results.

## Integration points
`IntelPTCollector` and `IntelPTPerThreadProcessTrace` both use this collection. Its `TryGetBinaryData` implements the same optional-return contract as the process-trace interface.

## Risks
The collection exposes mutable trace references through callbacks; callers must avoid invalidating the map while iterating. Buffer limits are not enforced here and must be applied by higher-level process-trace code when needed.

## Test/build signals
Compilation should validate move-only `IntelPTSingleBufferTrace` storage in the map. Runtime tests should focus on ownership lifetime, accounting, and optional binary-data routing.
