# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/AppleGetPendingItemsHandler.h

## Purpose
Declares the persistent helper used to fetch pending work items for a libdispatch queue through libBacktraceRecording. It exposes a small LLDB-side result structure while hiding injected-code and inferior-memory details.

## Important APIs/data structures
- `GetPendingItemsReturnInfo`: tracks inferior buffer pointer, byte size, and pending-item count.
- `GetPendingItems(Thread &, lldb::addr_t queue, lldb::addr_t page_to_free, uint64_t page_to_free_size, Status &)`: main API.
- `Detach()`: frees the cached LLDB-owned return buffer in the inferior.
- Private cached `UtilityFunction`, function mutex, return-buffer address, and return-buffer mutex.

## Control flow
Callers pass the target queue address and optionally a previous libBacktraceRecording page to free. The implementation compiles the helper lazily, performs the inferior call, and returns a buffer contract that the caller must parse and later free via a subsequent call.

## Dependencies
Depends on LLDB `Process`, `Thread`, `ValueList`, `UtilityFunction`, `CompilerType`, `Status`, and address types. Standard mutexes protect shared utility-function and return-buffer state.

## Integration points
Owned by `SystemRuntimeMacOSX` and used when populating pending `QueueItem` objects for an LLDB `Queue`. Its output feeds `SystemRuntimeMacOSX::PendingItemsForQueue` and ultimately `Queue::PushPendingQueueItem`.

## Risks
The result pointer belongs to the inferior, not the host. The header documents this ownership but does not enforce it. A raw process pointer ties object validity to the owning runtime plugin lifecycle.

## Test/build signals
Header correctness is checked by the MacOSX system runtime plugin build. Functional coverage comes from Apple queue introspection tests that expect pending work items to appear for dispatch queues.
