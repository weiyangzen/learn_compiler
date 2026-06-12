# Research: sources/llvm-project/libsycl/src/detail/event_impl.cpp

## Purpose
This file implements `EventImpl` lifetime, backend reporting, and wait behavior for `sycl::event` objects backed by liboffload events.

## Important APIs/Data Structures
The implemented methods are `EventImpl::~EventImpl`, `EventImpl::getBackend`, and `EventImpl::wait`. They operate on `MOffloadEvent` and `MPlatform`, which are declared in `event_impl.hpp`.

## Control Flow
Destruction ignores errors while destroying a non-null `ol_event_handle_t`. `getBackend` delegates to the associated platform. `wait` treats a null event as an already-complete default event, otherwise calls `olSyncEvent` through `callAndThrow`.

## Dependencies
The file includes `detail/event_impl.hpp` and `detail/platform_impl.hpp`. Runtime operations depend on liboffload event destruction/synchronization and offload utility exception translation.

## Integration Points
Public `event.cpp` delegates `event::wait` and `event::get_backend` here. Queue submissions or future command graph paths would create events through `EventImpl::createEventWithHandle`.

## Risks
`getBackend` has a TODO for default-constructed events, but `EventImpl` stores a platform reference, so true default events require careful construction semantics elsewhere. Destruction suppresses backend errors, which avoids throwing during teardown but can hide resource leaks.

## Test/Build Signals
No listed test directly validates event behavior. Build coverage comes from `event.cpp`; behavioral coverage needs event-producing queue operations and default event waits.
