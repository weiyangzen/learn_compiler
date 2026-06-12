# Research: sources/llvm-project/flang-rt/lib/cuda/allocator.cpp

## Purpose

`allocator.cpp` implements CUDA memory allocators and tracks asynchronous device allocations with their associated streams.

## Important APIs/Data Structures

Important APIs include `CUFRegisterAllocator`, `CUFGetAssociatedStream`, `CUFSetAssociatedStream`, `CUFResetStream`, `CUFAllocPinned`, `CUFFreePinned`, `CUFAllocDevice`, `CUFFreeDevice`, `CUFAllocManaged`, `CUFFreeManaged`, `CUFAllocUnified`, and `CUFFreeUnified`.

## Control Flow

Allocator registration installs pinned/device/managed/unified allocators into `allocatorRegistry`. Device async allocations are inserted into a sorted tracking array with stream and size; frees use `cudaFreeAsync` when the pointer is tracked and `cudaFree` otherwise.

## Dependencies

It depends on allocator registry, derived/descriptor/environment/lock/stat/terminator support, CUDA common macros, Fortran support, and CUDA allocation APIs.

## Integration Points

Descriptors select allocator positions for CUDA memory spaces, while stream APIs query/reset associations before destroying streams.

## Risks

The tracking array is manually allocated, sorted with `qsort`, and protected by a runtime `Lock`; wrong locking or sort handling can corrupt stream lookup. `findAllocation()` returns an unsigned value but uses `-1` as not-found, which relies on conversion behavior. Managed-device mode changes device allocation semantics.

## Test/Build Signals

Build signals are CUDA runtime linkage. Tests should cover allocator registration, async allocation/free on streams, stream reassociation/reset, managed-device mode, pinned memory, and tracked versus untracked frees.
