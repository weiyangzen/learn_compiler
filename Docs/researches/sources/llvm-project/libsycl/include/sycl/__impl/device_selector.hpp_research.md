# Research: sources/llvm-project/libsycl/include/sycl/__impl/device_selector.hpp

## Purpose
Declares standard SYCL device selector callables and aspect selector helpers.

## Important APIs/Data Structures
Defines `DeviceSelectorInvocableType`, `EnableIfDeviceSelectorIsInvocable`, `detail::SelectDevice`, exported `default_selector_v`, `gpu_selector_v`, `cpu_selector_v`, `accelerator_selector_v`, and overloads of `aspect_selector`.

## Control Flow
A selector scores each available `device`; `SelectDevice` chooses a non-rejected device. `aspect_selector` builds a callable from required/disallowed aspect lists.

## Dependencies
Direct includes/imports: sycl/__impl/aspect.hpp, sycl/__impl/detail/config.hpp, functional. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Selector scores drive default device choice. Callable constraints must accept valid user selectors while rejecting unrelated constructor overloads.

## Test/Build Signals
Compile signal for selector construction; runtime signal from device selection throwing or returning a selected device.
