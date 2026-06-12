# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/AppleGetThreadItemInfoHandler.h

## Purpose
Declares the persistent helper used to retrieve libdispatch item metadata associated with a thread id. This supports LLDB's libdispatch extended-backtrace feature by bridging from a live thread to the queue item that enqueued it.

## Important APIs/data structures
- `GetThreadItemInfoReturnInfo`: remote item-info buffer pointer and size.
- `GetThreadItemInfo(Thread &, lldb::tid_t thread_id, lldb::addr_t page_to_free, uint64_t page_to_free_size, Status &)`: main API.
- `Detach()`: releases the cached return buffer allocated by LLDB in the inferior.
- Private utility setup method, static injected source fields, cached `UtilityFunction`, and mutexes.

## Control flow
The caller supplies an execution thread plus the target thread id to inspect. The implementation is responsible for ensuring the utility function exists, performing the inferior call, and returning a parseable remote buffer description.

## Dependencies
Uses LLDB public types, `Process`, `Thread`, `ValueList`, `UtilityFunction`, `CompilerType`, and `Status`, plus standard mutex/vector/map includes.

## Integration points
Owned by `SystemRuntimeMacOSX` as `m_get_thread_item_info_handler`. It feeds `GetExtendedBacktraceThread` when the requested type is `libdispatch` and the thread does not already carry an item token.

## Risks
Ownership of the returned item buffer is external and depends on the runtime passing it back as `page_to_free` later. The class stores a raw process pointer and assumes the owner calls `Detach`/`Clear` during process teardown.

## Test/build signals
The MacOSX system runtime build compiles this header with its implementation. Runtime tests should cover extended backtraces for live libdispatch worker threads and behavior when libBacktraceRecording is absent.
