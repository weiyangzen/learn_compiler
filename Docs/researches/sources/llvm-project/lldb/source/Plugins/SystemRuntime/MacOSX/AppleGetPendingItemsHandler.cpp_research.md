# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/AppleGetPendingItemsHandler.cpp

## Purpose
Implements an inferior-call helper for `__introspection_dispatch_queue_get_pending_items`, returning the pending item references for a dispatch queue. It hides utility-function creation, argument marshalling, inferior return-buffer management, and remote memory reads behind `GetPendingItems`.

## Important APIs/data structures
- Static injected function `__lldb_backtrace_recording_get_pending_items`.
- `GetPendingItemsReturnInfo`: `items_buffer_ptr`, `items_buffer_size`, and `count`.
- `SetupGetPendingItemsFunction`: creates a C `UtilityFunction`, builds a `FunctionCaller`, and writes arguments.
- `GetPendingItems`: allocates a 32-byte return buffer, executes the helper, and reads three 64-bit results.
- `m_get_pending_items_impl_code`, `m_get_pending_items_return_buffer_addr`, and mutexes cache shared state.

## Control flow
`GetPendingItems` first rejects unsafe threads, then creates typed scalar `Value` arguments for return buffer, debug flag, queue address, previous page to free, and page size. After `SetupGetPendingItemsFunction` writes the argument block, `ExecuteFunction` runs the injected function. The injected helper optionally frees a prior page, calls libBacktraceRecording, stores the returned buffer pointer/size/count, and LLDB reads those fields back.

## Dependencies
Uses LLDB expression infrastructure, `ScratchTypeSystemClang`, `Process::AllocateMemory`, `ReadUnsignedIntegerFromMemory`, `Thread::SafeToCallFunctions`, and `LLDBLog::SystemRuntime`. The inferior helper depends on Mach VM APIs and libBacktraceRecording.

## Integration points
`SystemRuntimeMacOSX::GetPendingItemRefsForQueue` calls this handler to acquire the raw pending-items buffer, then parses either old-style item-ref arrays or new-style item-ref/code-address records. Returned pages are fed into the runtime's deferred cleanup variables.

## Risks
The implementation assumes a valid expression execution thread and available libBacktraceRecording symbol. If the utility function was not created, `GetPendingItems` later dereferences `m_get_pending_items_impl_code` to get the caller, so setup failures must return before use. Remote buffer size/count must be trusted enough to allocate/read into `DataBufferHeap` downstream.

## Test/build signals
Built into `lldbPluginSystemRuntimeMacOSX`. Runtime signals include successful pending queue-item population in LLDB queue views and `SystemRuntime` log entries showing returned page addresses, sizes, and counts.
