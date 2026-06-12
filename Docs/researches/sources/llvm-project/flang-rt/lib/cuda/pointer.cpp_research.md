# Research: sources/llvm-project/flang-rt/lib/cuda/pointer.cpp

## Purpose

`pointer.cpp` implements CUDA-aware Fortran pointer allocation, SOURCE= initialization, deallocation, and descriptor synchronization.

## Important APIs/Data Structures

`CUFPointerAllocate`, `CUFPointerAllocateSync`, `CUFPointerAllocateSource`, `CUFPointerAllocateSourceSync`, and `CUFPointerDeallocate` are exported.

## Control Flow

The wrappers delegate to the standard pointer runtime, optionally provide host-to-device initialization callbacks, set `pinned` from status, copy SOURCE data using CUDA memmove helpers, and synchronize global descriptors after host-side allocation/deallocation.

## Dependencies

It depends on CUDA pointer/descriptor/memmove headers, standard pointer runtime APIs, assignment implementation, descriptors, `Stat`, `Terminator`, and CUDA runtime headers.

## Integration Points

Lowered CUDA Fortran pointer operations call these entries so CUDA memory-space behavior layers over the generic pointer descriptor model.

## Risks

The SOURCE copy direction differs by `sourceIsDevice`, and sync variants must reflect host/device descriptor ownership. `pinned` status is approximate. Deallocation sync assumes a resolvable device global descriptor address.

## Test/Build Signals

Build signals are linkage with CUDA and core runtime. Tests should cover pointer allocate/deallocate, SOURCE= from host/device, descriptor sync, STAT/ERRMSG behavior, and polymorphic or derived pointer payloads using generic assignment.
