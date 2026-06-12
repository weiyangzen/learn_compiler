# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/allocator.h

## Purpose

This header declares lower-level CUDA memory allocator utilities and stream association APIs used by the CUDA Fortran runtime.

## Important APIs/data structures

- C ABI entry points include `CUFGetAssociatedStream`, `CUFSetAssociatedStream`, and `CUFRegisterAllocator`.
- `CUFResetStream` updates runtime stream state for a CUDA stream.
- Allocation/free pairs exist for pinned, device, managed, and unified memory: `CUFAllocPinned`/`CUFFreePinned`, `CUFAllocDevice`/`CUFFreeDevice`, `CUFAllocManaged`/`CUFFreeManaged`, and `CUFAllocUnified`/`CUFFreeUnified`.
- Allocation functions take a byte count and optional integer stream pointer.

## Control flow

Higher-level descriptor and allocation routines call these utilities to obtain memory of the required CUDA memory class. Stream association APIs let runtime objects or descriptors remember which CUDA stream they are associated with, and `CUFRegisterAllocator` installs allocator behavior for the runtime.

## Dependencies

The header includes local CUDA runtime `common.h`, descriptor constants, entry-name macros, and `cuda_runtime.h` for `cudaStream_t`.

## Integration points

- `memory.h`, `allocatable.h`, and `pointer.h` allocation paths depend on these memory-class helpers.
- `stream.h` exposes default and synchronization stream APIs that complement associated-stream handling.
- Generated code can call C ABI entry points through `RTDECL` names.

## Risks

- CUDA stream type is exposed in the public header, so CUDA headers must be available for CUDA builds.
- Allocation and free pairs must be matched by memory type.
- Stream pointer parameters use integer pointer representation in some APIs, so conversion discipline is important.
- Pinned, managed, unified, and device memory have different synchronization and accessibility rules.

## Test/build signals

Tests should compile with CUDA runtime headers, allocate and free each memory kind, associate streams with runtime objects, reset stream state, and verify allocator registration in CUDA-enabled runtime builds.
