# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/SystemRuntimeMacOSX.cpp

## Purpose
Implements LLDB's Apple/Darwin system runtime plugin. It discovers libdispatch queues, pending queue items, libdispatch extended backtraces, and thread queue metadata by combining target module symbols, libBacktraceRecording helper calls, and LLDB thread/process abstractions.

## Important APIs/data structures
- Plugin entry points: `LLDB_PLUGIN_DEFINE`, `CreateInstance`, `Initialize`, and `Terminate`.
- Queue APIs: `PopulateQueueList`, `PopulateQueuesUsingLibBTR`, `PopulatePendingItemsForQueue`, `CompleteQueueItem`.
- Extended backtrace APIs: `GetExtendedBacktraceTypes`, `GetExtendedBacktraceThread`, `GetExtendedBacktraceForQueueItem`, `GetExtendedBacktraceFromItemRef`.
- Layout readers: `ReadLibdispatchOffsets*`, `ReadLibpthreadOffsets*`, `ReadLibdispatchTSDIndexes*`.
- Parsers: `BacktraceRecordingHeadersInitialized`, `GetPendingItemRefsForQueue`, and `ExtractItemInfoFromBuffer`.

## Control flow
`CreateInstance` enables the plugin only for user-space Apple triples. The constructor registers abort-with-payload frame recognition and initializes the four libBacktraceRecording handlers. Queue population first tries libBacktraceRecording, parses queue records using symbol-provided offsets, then supplements missing queues from thread queue metadata. Pending items are fetched per queue, parsed into item refs plus optional code addresses, and wrapped as `QueueItem`s. Extended backtraces fetch item info from a live thread, item ref, or queue item and materialize `HistoryThread` objects with enqueueing call stacks.

## Dependencies
Depends on LLDB plugin manager, modules/symbols/object files, process/thread/queue APIs, `HistoryThread`, `ProcessStructReader`, Clang scratch type system, `DataExtractor`, `DataBufferHeap`, and the four AppleGet* handlers. Runtime data depends on `libBacktraceRecording.dylib`, `libdispatch.dylib`, `libSystem.B.dylib`, and `libsystem_pthread.dylib` symbols.

## Integration points
Implements the `SystemRuntime` interface consumed by `Process` and LLDB queue/thread commands. It maps Darwin libdispatch internals into LLDB `Queue`, `QueueItem`, and synthetic `HistoryThread` objects. `AddThreadExtendedInfoPacketHints` sends pthread/libdispatch offset hints to remote stubs that can populate thread extended info.

## Risks
The code depends on private Apple runtime layout symbols and versioned offsets, so missing or changed symbols reduce functionality. Remote buffers are deallocated lazily through `m_page_to_free`, so errors between calls can delay cleanup. `SafeToCallFunctionsOnThisThread` only blocks `__select`, leaving other unsafe call sites to generic thread checks. Parsers trust buffer sizes/counts from the inferior enough to iterate through variable-length records.

## Test/build signals
Built by `lldbPluginSystemRuntimeMacOSX`. High-value validation includes Darwin queue-list tests, pending queue item tests, `libdispatch` extended backtrace tests, thread extended-info packet tests, and logs under `LLDBLog::SystemRuntime` showing successful symbol discovery and queue/item parsing.
