# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTThreadTraceCollection.cpp

## Purpose
Implements a map of tid-specific Intel PT single-buffer traces and accounting for their total buffer usage.

## Important APIs/data structures
The collection stores `DenseMap<tid_t, IntelPTSingleBufferTrace>` and `m_total_buffer_size`. It supports membership checks, start/stop, iteration, lookup, clear, count, total size, and binary data routing.

## Control flow
`TraceStart` rejects duplicate tids, creates a single-buffer trace for the tid, updates total buffer size, and inserts it. `TraceStop` rejects untraced tids, subtracts that buffer size, and erases the trace. `TryGetBinaryData` only handles requests with a tid and `kIptTrace` kind; nonmatching requests return `std::nullopt`.

## Dependencies
The implementation depends on `IntelPTSingleBufferTrace`, Intel PT data kind constants, LLVM `DenseMap`, `Expected`, and error creation helpers.

## Integration points
This class is used both for explicit thread tracing in `IntelPTCollector` and as the storage backend for `IntelPTPerThreadProcessTrace`. Its binary data routing participates in the collector's process-trace then thread-trace fallback order.

## Risks
Accurate total buffer accounting depends on every insert and erase updating `m_total_buffer_size`. Returning `std::nullopt` for untraced tids lets other trace stores answer, so callers must distinguish "not mine" from real errors.

## Test/build signals
Tests should cover duplicate start errors, stop of untraced tids, total size after start/stop/clear, callback iteration, and binary data behavior for missing tid, wrong kind, untraced tid, and traced tid.
