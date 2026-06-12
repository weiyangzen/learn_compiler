# Research: sources/llvm-project/flang-rt/unittests/Runtime/CUDA/Allocatable.cpp

## Purpose
Tests CUDA-aware allocatable runtime behavior, including device allocation, descriptor synchronization, associated stream tracking, and stream destruction.

## Important APIs/data structures
Uses `Descriptor`, `kDeviceAllocatorPos`, `RTNAME(CUFRegisterAllocator)`, `RTNAME(AllocatableSetBounds)`, `RTNAME(AllocatableAllocate)`, `RTNAME(AllocatableDeallocate)`, `RTNAME(CUFDescriptorSync)`, `RTDECL(CUFGetAssociatedStream)`, `RTDECL(CUFSetAssociatedStream)`, and `RTNAME(CUFStreamDestroy)`.

## Control flow
Tests register CUDA allocators, create allocatable descriptors marked as device allocations, allocate/deallocate them with and without async stream objects, synchronize with CUDA, inspect stream association for allocated base addresses, set streams explicitly, check null-base error status, and ensure destroying a stream clears its association.

## Dependencies
Depends on CUDA runtime, GoogleTest, allocator registry, descriptors, status codes, terminator support, public CUDA allocator/common/descriptor/stream APIs, and public allocatable APIs.

## Integration points
Built into `FlangCufRuntimeTests` when CUF is enabled. It validates runtime entry points used for CUDA Fortran device allocatables.

## Risks
Requires a working CUDA runtime and device-capable test environment. Stream lifetime and pointer association state are global/runtime-managed and can be sensitive to cleanup order.

## Test/build signals
Passes when CUDA calls return `cudaSuccess`, allocation state changes as expected, and associated stream queries return the expected stream or null.
