# Research: sources/llvm-project/libsycl/src/detail/queue_impl.hpp

## Purpose
This header declares `QueueImpl`, the internal implementation for `sycl::queue` over liboffload queue handles.

## Important APIs/Data Structures
`QueueImpl` derives from `std::enable_shared_from_this`. It stores `MOffloadQueue`, `MIsInorder`, `MAsyncHandler`, `MPropList`, `MDevice`, and `MContext`. Public APIs include factory `create`, `getBackend`, `getContext`, `getDevice`, `isInOrder`, and `wait`.

## Control Flow
Public queue constructors call `QueueImpl::create`, which appends a private construction tag and returns a shared pointer. Later queue operations delegate to simple accessors or `wait`.

## Dependencies
The header includes libsycl queue/config headers, `OffloadAPI.h`, and `<memory>`. It forward-declares `ContextImpl`, `DeviceImpl`, and `EventImpl`.

## Integration Points
`queue.cpp` is the public API wrapper. `usm_functions.cpp` depends on queue accessors to resolve context and device for allocation overloads.

## Risks
Async handler and property list are preserved but not used in listed implementation code. Any future submission API must decide how to surface asynchronous exceptions and whether to honor queue properties.

## Test/Build Signals
`alloc_functions.cpp` verifies queue construction enough to allocate USM through queue overloads. Additional tests are needed for wait behavior, properties, and async exception handling.
