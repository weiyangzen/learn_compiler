# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadCollection.h

## Purpose

`ThreadCollection.h` defines a small mutex-protected container for thread shared pointers, used when generic thread iteration is needed without the process-specific behavior of `ThreadList`.

## Important APIs and Data Structures

- `ThreadCollection::collection` is `std::vector<lldb::ThreadSP>`.
- `ThreadIterable` is a `LockingAdaptedIterable` over the collection guarded by a recursive mutex.
- Constructors create an empty collection or initialize from an existing vector.
- Mutators include `AddThread`, `AddThreadSortedByIndexID`, and `InsertThread`.
- Accessors include `GetSize`, `GetThreadAtIndex`, `Threads`, and virtual `GetMutex`.

## Control Flow

Clients add or insert thread shared pointers into `m_threads`, optionally preserving ascending thread index IDs. Iteration is exposed through `Threads()`, which adapts the vector and mutex into a locking iterable. `ThreadList` subclasses this container and overrides behavior where process updates or selected-thread handling are required.

## Dependencies

The header depends on mutexes, vectors, `Iterable`, LLDB private declarations, thread shared pointers, and recursive mutex locking.

## Integration Points

`ThreadList` inherits from `ThreadCollection` for process-owned threads. Other code that only needs a stable iterable container can use this base class without triggering process thread-list refresh logic.

## Risks

Index parameters are vector positions, not LLDB thread index IDs; confusing them can select the wrong thread. Returning thread shared pointers while the collection may later change requires callers to respect lifetime and locking assumptions. Sorted insertion relies on valid `Thread::GetIndexID` ordering.

## Test/Build Signals

Build signals include thread-list code compiling through this base. Runtime signals include correct size/index access, sorted insertion by index ID, safe iteration under the recursive mutex, and no accidental process update side effects when using the generic collection.
