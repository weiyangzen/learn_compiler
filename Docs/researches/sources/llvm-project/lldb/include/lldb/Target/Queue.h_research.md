# Research: sources/llvm-project/lldb/include/lldb/Target/Queue.h

## Purpose
`Queue.h` defines LLDB's representation of a libdispatch/Grand Central Dispatch queue in a debugged process. It captures queue identity, name, kind, running/pending work counts, associated threads, pending work items, and the inferior `dispatch_queue_t` address.

## Important APIs/Data Structures
`Queue` is `enable_shared_from_this` and stores a weak process pointer, `queue_id_t`, queue name, running and pending work counts, vector of `QueueItemSP`, `dispatch_queue_t` address, and `QueueKind`.

Public APIs include `GetID`, `GetName`, `GetIndexID`, `GetThreads`, `GetPendingItems`, `GetProcess`, `GetNumRunningWorkItems`, `GetNumPendingWorkItems`, `GetLibdispatchQueueAddress`, setters for counts/address/kind, `PushPendingQueueItem`, and `GetKind`.

## Control Flow
`Queue` is a mostly passive data model. A `SystemRuntime` or process plugin constructs queues and sets counts, kind, address, and pending items. Consumers ask the queue for current associated threads and queued work when rendering queue information at a process stop.

## Dependencies
The class depends on `QueueItem`, LLDB enumerations and forward declarations, `ProcessSP/WP`, `ThreadSP`, `QueueItemSP`, `queue_id_t`, `addr_t`, and `QueueKind`. It uses STL strings and vectors.

## Integration Points
Each `Process` owns a `QueueList` that stores `Queue` objects for a stop. `SystemRuntime` plugins populate these objects from platform-specific queue inspection. Threads can be associated with queue IDs, and queue items can produce extended backtraces.

## Risks
Queue identity is stop-specific and runtime-sourced; stale queue lists can show incorrect counts or thread associations if not invalidated when process stop IDs change. The class stores a weak process pointer, so callers must handle expired processes. Pending item vectors are mutable without internal locking, relying on higher-level list/process synchronization.

## Test/Build Signals
Build signals are inclusion by SystemRuntime and public API layers. Tests should cover queue creation, ID/name/index behavior, kind changes, running/pending counts, pending item insertion, dispatch queue address reporting, associated thread lookup, and queue-list refresh at different stop IDs.
