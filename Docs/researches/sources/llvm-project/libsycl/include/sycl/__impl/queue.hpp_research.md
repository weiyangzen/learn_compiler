# Research: sources/llvm-project/libsycl/include/sycl/__impl/queue.hpp

## Purpose
Declares public `sycl::queue` for scheduling work on a device/context.

## Important APIs/Data Structures
Defines constructors for default selector, explicit async handler, selector plus handler, device, and property list combinations; also equality, `get_backend`, `get_context`, `get_device`, `is_in_order`, `get_info`, `get_backend_info`, `wait`, private shared `QueueImpl`, and hash support.

## Control Flow
Constructors select a device or accept one, then create a queue implementation with an async handler and properties. Query methods forward to the implementation wrapper.

## Dependencies
Direct includes/imports: sycl/__impl/async_handler.hpp, sycl/__impl/device.hpp, sycl/__impl/property_list.hpp, sycl/__impl/detail/config.hpp, sycl/__impl/detail/default_async_handler.hpp, sycl/__impl/detail/obj_utils.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Overload/SFINAE interactions between selectors and async handlers are subtle. Queue lifetime owns backend queue resources through shared impl.

## Test/Build Signals
Compile/link signal from queue constructors and `wait`; runtime signal from backend queue creation and synchronization.
