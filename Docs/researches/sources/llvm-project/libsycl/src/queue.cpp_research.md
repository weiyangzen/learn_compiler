# Research: sources/llvm-project/libsycl/src/queue.cpp

## Purpose
This file implements public `sycl::queue` construction and simple accessors by delegating to `detail::QueueImpl`.

## Important APIs/Data Structures
Implemented APIs are the `queue(device, async_handler, property_list)` constructor, `get_backend`, `get_context`, `get_device`, `is_in_order`, and `wait`.

## Control Flow
Construction unwraps the public device into `DeviceImpl` and creates a shared `QueueImpl`. Accessors wrap private context/device references back into public SYCL objects. `wait` delegates to implementation synchronization.

## Dependencies
The file includes context and queue headers, plus `detail/context_impl.hpp`, `detail/device_impl.hpp`, and `detail/queue_impl.hpp`.

## Integration Points
USM allocation overloads use queue accessors to resolve context/device. Tests construct a default queue through public headers, which should eventually route into this constructor or related constructors in unlisted files.

## Risks
Only this constructor is visible in the listed file; default queue construction support may live elsewhere or in headers. Queue properties and async handling are stored by `QueueImpl` but not acted upon in this subset.

## Test/Build Signals
`alloc_functions.cpp` depends on queue construction, context retrieval, device retrieval, and freeing through a queue.
