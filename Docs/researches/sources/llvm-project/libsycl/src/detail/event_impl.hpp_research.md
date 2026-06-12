# Research: sources/llvm-project/libsycl/src/detail/event_impl.hpp

## Purpose
This header declares `EventImpl`, the internal implementation of `sycl::event` over a liboffload `ol_event_handle_t`.

## Important APIs/Data Structures
`EventImpl` stores `MOffloadEvent` and `PlatformImpl &MPlatform`. The public API includes `createEventWithHandle`, destructor, `getBackend`, `wait`, `getHandle`, and `getPlatformImpl`. Creation is gated by a `PrivateTag` passed by the static factory.

## Control Flow
Callers create an event wrapper from a raw liboffload event and platform. Public event methods later delegate to this implementation for synchronization and backend queries. The destructor owns release of the event handle.

## Dependencies
The file depends on SYCL backend/config headers, `OffloadAPI.h`, and `<memory>`. It forward-declares `PlatformImpl`; implementation includes the full platform header.

## Integration Points
`event.cpp` is the public facade. Future queue submission code is expected to translate liboffload command events into `shared_ptr<EventImpl>` through `createEventWithHandle`.

## Risks
The platform is a reference, so event lifetime must not exceed the platform cache lifetime. A null handle is allowed for default-completed event semantics, but the constructor still requires a platform reference.

## Test/Build Signals
Compilation validates factory and public method declarations. Runtime signal is currently limited in the listed tests because no test creates or waits on nontrivial events.
