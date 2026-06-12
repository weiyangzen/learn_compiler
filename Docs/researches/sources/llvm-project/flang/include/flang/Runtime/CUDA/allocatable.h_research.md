# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/allocatable.h

## Purpose

This header declares CUDA Fortran runtime entry points for allocating and deallocating allocatable descriptors, including synchronized and source-initialized forms.

## Important APIs/data structures

- `CUFAllocatableAllocate` allocates the storage described by a `Descriptor`.
- `CUFAllocatableAllocateSync` allocates and synchronizes descriptor state when necessary.
- `CUFAllocatableAllocateSource` allocates and assigns from a source descriptor without the sync variant's extra synchronization.
- `CUFAllocatableAllocateSourceSync` performs source allocation with descriptor synchronization.
- `CUFAllocatableDeallocate` deallocates storage described by an allocatable descriptor.
- Common parameters include optional stream, pinned flag, STAT handling, error-message descriptor, source location, device initialization flag, and source-device flag.

## Control flow

Generated code or runtime helpers pass a Fortran descriptor to the allocation API. The runtime chooses CUDA memory behavior based on descriptor metadata and optional flags, optionally copies data from a source descriptor, synchronizes descriptor state if required, and returns an integer status compatible with Fortran allocation semantics.

## Dependencies

The header includes `flang/Runtime/descriptor-consts.h` for `Descriptor` and `flang/Runtime/entry-names.h` for `RTDECL`/`RTDEF` symbol decoration.

## Integration points

- Lowered CUDA Fortran `ALLOCATE` and `DEALLOCATE` operations target these C ABI functions.
- Descriptor synchronization integrates with CUDA descriptor helpers in `descriptor.h`.
- Stream and pinned options connect to allocator and stream runtime services.
- STAT and ERRMSG parameters integrate with Fortran allocation error reporting.

## Risks

- Host/device descriptor synchronization must match the allocation path or kernels can see stale metadata.
- Optional `stream` and `pinned` pointers require null-safe handling.
- Source allocation must respect whether the source is already device-resident.
- `RTDECL` versus `RTDEF` symbol decoration must match implementation and generated-code expectations.

## Test/build signals

Tests should cover plain allocation, synchronized allocation, allocation from host and device sources, pinned allocation, stream-specific allocation, STAT/ERRMSG behavior, source-location diagnostics, and deallocation after failed or partial allocation.
