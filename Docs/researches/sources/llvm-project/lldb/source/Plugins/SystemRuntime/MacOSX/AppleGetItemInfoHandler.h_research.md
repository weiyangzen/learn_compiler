# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/AppleGetItemInfoHandler.h

## Purpose
Declares the handler responsible for calling libBacktraceRecording to obtain detailed metadata for a single dispatch item reference. The class is intentionally persistent so the injected utility function and return buffer can be reused across many item lookups.

## Important APIs/data structures
- `AppleGetItemInfoHandler(Process *process)`: binds the handler to an LLDB process.
- `GetItemInfoReturnInfo`: carries `item_buffer_ptr` and `item_buffer_size`, with invalid pointer as the failure sentinel.
- `GetItemInfo(Thread &, lldb::addr_t item, lldb::addr_t page_to_free, uint64_t page_to_free_size, Status &)`: primary API.
- `Detach()`: releases cached inferior return-buffer memory.
- Private `SetupGetItemInfoFunction`, static function name/code, cached `UtilityFunction`, cached return-buffer address, and mutexes.

## Control flow
The header defines a two-step model: callers ask `GetItemInfo` for a specific item ref, and the implementation ensures the injected helper exists before executing it. Cleanup is split between optional per-call deallocation of prior libBacktraceRecording pages and `Detach` cleanup of LLDB's own cached return buffer.

## Dependencies
The declaration uses LLDB public address/thread types, `Process`, `Thread`, `ValueList`, `UtilityFunction`, `CompilerType`, and `Status`. It also relies on standard `mutex`, `memory`, and collection headers.

## Integration points
`SystemRuntimeMacOSX` owns an instance as `m_get_item_info_handler` and uses it for `CompleteQueueItem` and extended backtrace lookup from an existing item ref. The returned buffer contract matches `SystemRuntimeMacOSX::ExtractItemInfoFromBuffer`.

## Risks
The returned buffer pointer belongs to the inferior and must be freed separately with Mach VM deallocation; the handler only frees its cached return buffer on detach. The class stores a raw `Process *`, so lifecycle is coordinated by the owning `SystemRuntimeMacOSX`.

## Test/build signals
Compilation requires the implementation file to define the static utility-function fields and all methods. Behavior is exercised indirectly by libdispatch queue-item introspection and extended-backtrace tests on Apple targets with libBacktraceRecording available.
