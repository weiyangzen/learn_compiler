# Research: sources/llvm-project/flang-rt/lib/cuda/allocatable.cpp

## Purpose

`allocatable.cpp` implements CUDA-aware wrappers for Fortran allocatable allocation, SOURCE= initialization, deallocation, and host-to-device descriptor synchronization.

## Important APIs/Data Structures

`CUFAllocatableAllocateSync`, `CUFAllocatableAllocate`, `CUFAllocatableAllocateSource`, `CUFAllocatableAllocateSourceSync`, and `CUFAllocatableDeallocate` are the exported entries.

## Control Flow

The wrappers delegate core allocation/deallocation to the standard allocatable runtime, optionally pass CUDA memcpy hooks for device initialization, set the `pinned` result from status, copy SOURCE data using host/device memmove helpers, and synchronize a global device descriptor after host-side allocation/deallocation.

## Dependencies

It depends on CUDA allocatable/common/descriptor/memmove headers, standard allocatable runtime APIs, descriptors, assignment implementation, `Stat`, `Terminator`, and `cuda_runtime.h`.

## Integration Points

Lowered CUDA Fortran allocatable operations call these entries so the existing descriptor/allocation semantics are reused while CUDA memory movement and global descriptor state are handled.

## Risks

The source/device direction controls which memmove helper is used and is easy to invert. Descriptor synchronization is host-only and assumes `CUFGetDeviceAddress` can find the device symbol. `pinned` is currently derived from final status rather than allocator internals.

## Test/Build Signals

Build signals are linkage with CUDA and core runtime. Tests should cover allocate/deallocate with and without STAT, SOURCE= from host and device, descriptor sync for global allocatables, and pinned/status outcomes.
