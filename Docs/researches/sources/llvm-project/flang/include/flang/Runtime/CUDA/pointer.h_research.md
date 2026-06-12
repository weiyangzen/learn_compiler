# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/pointer.h

## Purpose

This header declares CUDA Fortran runtime entry points for allocating and deallocating pointer descriptors, including synchronized and source-initialized forms analogous to allocatable support.

## Important APIs/data structures

- `CUFPointerAllocate` allocates storage for a pointer descriptor.
- `CUFPointerAllocateSync` performs allocation with needed descriptor synchronization.
- `CUFPointerAllocateSource` allocates and assigns data from a source descriptor.
- `CUFPointerAllocateSourceSync` combines source allocation with synchronization.
- `CUFPointerDeallocate` deallocates pointer descriptor storage.
- Parameters include optional stream, pinned flag, STAT/ERRMSG handling, source location, device initialization, and source-device status.

## Control flow

Lowered CUDA Fortran pointer allocation calls one of these APIs with the descriptor and optional allocation controls. The runtime allocates memory, initializes or copies data when requested, synchronizes descriptor state if the selected entry point requires it, and returns a Fortran-compatible status.

## Dependencies

The header includes runtime descriptor constants and entry-name macros for descriptor declarations and ABI symbol decoration.

## Integration points

- Pointer `ALLOCATE`, source allocation, and `DEALLOCATE` lowering targets these functions.
- Memory and allocator helpers provide actual CUDA allocation behavior.
- Descriptor synchronization APIs keep host and device descriptor views consistent.
- Parser support for CUDA allocation options such as stream and pinned flows into these runtime parameters.

## Risks

- Pointer allocation semantics differ from allocatable semantics in ownership and association state; implementation must preserve Fortran pointer rules.
- Source allocation must handle host/device source location correctly.
- Stream and pinned optional pointers must be interpreted consistently with allocatable APIs.
- Descriptor synchronization errors can leave pointer association stale on host or device.

## Test/build signals

Tests should cover pointer allocation and deallocation, synchronized pointer descriptors, source allocation from host/device data, pinned and stream options, STAT/ERRMSG behavior, and pointer association state after failure.
