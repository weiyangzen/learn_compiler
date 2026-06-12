# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/descriptor.h

## Purpose

This header declares CUDA runtime entry points for allocating, freeing, locating, synchronizing, and checking Fortran descriptors used with device and unified memory.

## Important APIs/data structures

- `CUFAllocDescriptor` allocates a descriptor in managed memory.
- `CUFFreeDescriptor` frees a descriptor allocated in managed or unified memory.
- `CUFGetDeviceAddress` maps a host pointer to its registered device pointer.
- `CUFDescriptorSync` synchronizes one descriptor from another.
- `CUFSyncGlobalDescriptor` finds and synchronizes a global descriptor registered for a host pointer.
- `CUFDescriptorCheckSection` validates a descriptor section passed to a kernel.

## Control flow

Generated code or runtime allocation paths create descriptors, register or map host/device addresses, synchronize descriptor contents before kernels or after host updates, and check descriptor sections at kernel boundaries. All APIs expose optional source location for diagnostics.

## Dependencies

The header includes descriptor constants, entry-name macros, and `<cstddef>`. It uses `Descriptor` from the runtime descriptor declarations.

## Integration points

- Allocation APIs in `allocatable.h` and `pointer.h` need descriptor synchronization.
- Registration APIs connect global host descriptors with device symbols.
- Memory transfer APIs operate on descriptors whose addresses may need device mapping.
- Kernel launch paths can validate descriptor sections before device execution.

## Risks

- Incorrect host/device address mapping can corrupt descriptor use in kernels.
- Synchronization direction must be explicit; `dst` and `src` reversal would be severe.
- Managed versus unified descriptor lifetime must match the freeing API.
- Descriptor section checks may be required to catch invalid slices before kernel launch.

## Test/build signals

Tests should allocate/free descriptors, synchronize host-to-device descriptor contents, resolve device addresses, synchronize registered globals, validate descriptor sections, and verify diagnostic source locations on CUDA errors.
