# Research: sources/llvm-project/flang-rt/lib/cuda/descriptor.cpp

## Purpose

`descriptor.cpp` implements CUDA descriptor allocation, synchronization, global device address lookup, and contiguity validation helpers.

## Important APIs/Data Structures

`CUFAllocDescriptor`, `CUFFreeDescriptor`, `CUFGetDeviceAddress`, `CUFDescriptorSync`, `CUFSyncGlobalDescriptor`, and `CUFDescriptorCheckSection` are exported.

## Control Flow

Descriptor storage is allocated/freed with managed memory. Global host symbols are resolved to device addresses with `cudaGetSymbolAddress`; descriptor bytes are copied host-to-device with `cudaMemcpy`; section checks crash if a device array section descriptor is noncontiguous.

## Dependencies

It depends on CUDA descriptor/allocator/common headers, runtime descriptors, `Terminator`, and CUDA runtime APIs.

## Integration Points

CUDA allocatable/pointer wrappers use these functions to keep descriptors visible to kernels synchronized with host-side descriptor changes.

## Risks

Symbol lookup only works for CUDA-registered globals. `CUFDescriptorSync` copies `src->SizeInBytes()`, so descriptor layout and addendum size must be correct. Noncontiguous sections are rejected rather than copied through a general path.

## Test/Build Signals

Build signals are CUDA runtime linkage. Tests should verify managed descriptor allocation, global descriptor sync after allocation/deallocation, missing-symbol diagnostics, and noncontiguous device-section rejection.
