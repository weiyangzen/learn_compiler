# Research: sources/llvm-project/lldb/include/lldb/Utility/Locked.h

## Purpose
`Locked.h` provides RAII wrappers that combine a lock with pointer-like access to protected data. It helps APIs return safe temporary access objects instead of exposing raw pointers without synchronization.

## Important APIs/Data Structures
`detail::LockedAccessors` supplies pointer-style `operator*`, `operator->`, and boolean checks. `Locked<PtrT, Mutex>` owns a `std::unique_lock<Mutex>` and a pointer-like object. `SharedLocked<PtrT, Mutex>` owns a shared lock, with static assertions requiring const pointee access. Aliases include `LockedPtr`, `LockedSP`, `LockedUP`, `SharedLockedPtr`, `SharedLockedSP`, and `SharedLockedUP`.

## Control Flow
A producer constructs a `Locked` or `SharedLocked` from a mutex/lock plus pointer-like value and returns it by move. Consumers use pointer syntax while the wrapper object remains alive. Destruction releases the lock after the protected pointer access ends.

## Dependencies
The header depends on LLVM `RWMutex`, standard assert, memory, mutex, shared_mutex, type_traits, and utility headers.

## Integration Points
These wrappers support thread-safe accessors across LLDB subsystems that maintain mutable shared state. The shared-lock aliases are suited to read-mostly data guarded by LLVM RW mutexes.

## Risks
The wrappers do not validate that the pointer actually belongs to data protected by the mutex. Returning or storing raw references obtained from `operator*` after the wrapper dies defeats the safety model. Shared-locked variants enforce constness but cannot prevent mutation through other aliases.

## Test/Build Signals
Compile tests should cover raw, shared, and unique pointer aliases with custom mutexes. Runtime tests can assert lock ownership by blocking competing writers while a wrapper is alive.
