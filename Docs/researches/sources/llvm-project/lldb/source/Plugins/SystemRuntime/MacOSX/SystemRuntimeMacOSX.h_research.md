# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/SystemRuntimeMacOSX.h

## Purpose
Declares the Darwin system runtime plugin class and its private data model for libdispatch, libpthread, and libBacktraceRecording integration. It extends LLDB's `SystemRuntime` interface with Apple-specific queue and extended-backtrace support.

## Important APIs/data structures
- Public override surface: plugin lifecycle, `Detach`, queue population, queue metadata lookup, pending item completion, extended backtrace creation, packet hints, and function-call safety.
- `libBacktraceRecording_info`: version and data offsets for queue/item records.
- `ItemInfo`: parsed enqueueing metadata including item refs, call stack, labels, queue ids, and stop id.
- `LibdispatchOffsets`, `LibdispatchVoucherOffsets`, `LibdispatchTSDIndexes`, and `LibpthreadOffsets`: cached target-layout descriptors.
- `PendingItemsForQueue` and `ItemRefAndCodeAddress`: normalized pending item references from old/new libBacktraceRecording formats.

## Control flow
The class owns helper handlers and caches runtime layout data lazily. Public methods satisfy `SystemRuntime` queries, while private readers discover offset symbols and private parsers decode remote buffers into LLDB data structures.

## Dependencies
Includes LLDB `ModuleList`, `Process`, `QueueItem`, `SystemRuntime`, `StructuredData`, `UUID`, and all four AppleGet* handler declarations. It also uses recursive locking and standard containers for cached state.

## Integration points
Instances are created through LLDB plugin registration and attached to a `Process`. The class is the bridge between low-level Apple runtime metadata and the generic LLDB queue/thread APIs used by commands and UI clients.

## Risks
Several private layout structs encode assumptions about libdispatch/libpthread versions and field sizes. The class stores a raw `Process *` inherited from `SystemRuntime` plus raw inferior addresses, so teardown must clear/detach in the right order. There is a duplicated initialization assignment for `dqo_target_queue`, suggesting this structure has historically been maintained by hand.

## Test/build signals
Compilation validates the override contract against `SystemRuntime`. Runtime tests should check queue names/ids/kinds, pending item completion, extended-backtrace type enumeration, and remote packet hints on Apple targets.
