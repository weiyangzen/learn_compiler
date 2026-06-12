# Research: sources/llvm-project/libsycl/include/sycl/__impl/device.hpp

## Purpose
Declares the public `sycl::device` class for representing executable devices.

## Important APIs/Data Structures
Defines default and selector constructors, copy/move/equality, `is_cpu`, `is_gpu`, `is_accelerator`, `get_platform`, `get_backend`, `get_info`, `get_backend_info`, `has`, three `create_sub_devices` overload templates, static `get_devices`, private `detail::DeviceImpl*`, and hash support.

## Control Flow
Constructors select or wrap a `DeviceImpl`; query methods forward to implementation; subdevice templates are declared for explicit implementation/instantiation elsewhere.

## Dependencies
Direct includes/imports: sycl/__impl/aspect.hpp, sycl/__impl/backend.hpp, sycl/__impl/device_selector.hpp, sycl/__impl/info/device.hpp, sycl/__impl/detail/config.hpp, sycl/__impl/detail/obj_utils.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
The raw `DeviceImpl*` assumes platform-owned implementation lifetime. Selector SFINAE excludes the private impl constructor path and must remain correct.

## Test/Build Signals
Compile signal for public API; link signal depends on definitions and explicit template instantiations.
