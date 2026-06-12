# Research: sources/llvm-project/lldb/include/lldb/Target/QueueList.h

## Purpose
`QueueList.h` defines the per-process container for libdispatch/GCD queue snapshots. A `Process` owns a `QueueList`, and a `SystemRuntime` populates it when process execution is paused.

## Important APIs/Data Structures
`QueueList` stores a `Process *`, a stop ID indicating validity, a vector of `QueueSP`, and a mutex. Public APIs include `GetSize`, `GetQueueAtIndex`, iterable `Queues`, `Clear`, `AddQueue`, `FindQueueByID`, `FindQueueByIndexID`, and `GetMutex`.

`QueueIterable` is a `LockingAdaptedIterable<std::mutex, collection>` that allows callers to iterate while holding the list mutex.

## Control Flow
The process refreshes queue information lazily through `Process::UpdateQueueListIfNeeded`. Runtime-specific code clears and repopulates the list for the current stop ID. Consumers then query by index, queue ID, index ID, or iterable view.

## Dependencies
The header depends on `Iterable`, `UserID`, LLDB queue/process forward declarations, STL vector, and mutex.

## Integration Points
`Process` is a friend and directly coordinates stop-ID validity. `Queue` and `QueueItem` objects stored here feed debugger commands and SB APIs for queue inspection.

## Risks
Queue snapshots are only meaningful for a stopped process and a specific stop ID. Forgetting to clear or update can expose stale queues. Callers that bypass `QueueIterable` or `GetMutex` could race with refresh operations.

## Test/Build Signals
Tests should cover list clearing, addition, indexed lookup, ID and index-ID lookup, iterator locking behavior, and process stop-ID based refresh through `Process::GetQueueList`/`Queues`.
