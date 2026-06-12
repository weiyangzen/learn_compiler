# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTPerThreadProcessTrace.cpp

## Purpose
Implements process tracing by starting one Intel PT single-buffer trace per thread, including future threads added through process tracing hooks.

## Important APIs/data structures
The class wraps `IntelPTThreadTraceCollection` and stores the original `TraceIntelPTStartRequest` as `m_tracing_params`. `Start` creates an instance and traces all current tids. `GetState` emits one `TraceThreadState` per traced thread with Intel PT buffer size metadata.

## Control flow
`TraceStart` enforces `process_buffer_size_limit` before adding a new thread trace. `TraceStop` delegates to the collection. `TryGetBinaryData` routes directly to the collection. Startup accumulates errors from attempting to trace each current thread and aborts if any thread cannot be traced.

## Dependencies
The implementation depends on `IntelPTThreadTraceCollection`, `IntelPTSingleBufferTrace`, trace packet types, and LLVM `joinErrors`/`Expected` handling.

## Integration points
`IntelPTCollector` creates this strategy for non-per-CPU process tracing and forwards thread-created and thread-destroyed events to it. The strategy satisfies the same `IntelPTProcessTrace` interface as the per-core implementation.

## Risks
The code dereferences `process_buffer_size_limit`, so requests entering this path are expected to carry a valid limit. Starting many threads can partially build state before a later error is joined and returned. Buffer accounting relies on the collection's total buffer size staying accurate.

## Test/build signals
Tests should cover initial tracing of multiple tids, limit rejection for new tids, state emission, binary data retrieval by tid, and failure propagation when one thread trace cannot start.
