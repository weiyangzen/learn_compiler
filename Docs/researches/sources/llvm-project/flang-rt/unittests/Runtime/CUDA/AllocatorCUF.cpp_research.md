# Research: sources/llvm-project/flang-rt/unittests/Runtime/CUDA/AllocatorCUF.cpp

## Purpose
Tests CUDA Fortran allocator registration and basic allocation paths for device, pinned, and descriptor storage.

## Important APIs/data structures
Uses `Descriptor`, allocator positions `kDeviceAllocatorPos` and `kPinnedAllocatorPos`, `RTNAME(CUFRegisterAllocator)`, `RTNAME(AllocatableSetBounds)`, `RTNAME(AllocatableAllocate)`, `RTNAME(AllocatableDeallocate)`, `RTNAME(CUFAllocDescriptor)`, and `RTNAME(CUFFreeDescriptor)`.

## Control flow
Each test registers CUDA allocators, creates an allocatable descriptor, sets its allocator index, assigns bounds, allocates storage through the generic allocatable API, validates allocation state, and deallocates. The descriptor allocation test directly allocates and frees descriptor storage sized from an existing descriptor.

## Dependencies
Depends on CUDA runtime, GoogleTest, runtime allocator registry and descriptor internals, terminator support, public CUDA allocator/descriptor APIs, and allocatable APIs.

## Integration points
Built into `FlangCufRuntimeTests`; verifies that generic descriptor allocation routes correctly through CUF allocator registration.

## Risks
Allocator index constants and descriptor addendum behavior are ABI-sensitive. Pinned and device allocation failures can be environment-dependent.

## Test/build signals
Expected signals are non-null descriptor/device allocations and `IsAllocated` transitions without CUDA error reports.
