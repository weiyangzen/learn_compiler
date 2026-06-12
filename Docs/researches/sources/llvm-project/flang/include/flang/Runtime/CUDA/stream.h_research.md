# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/stream.h

## Purpose

This header declares CUDA stream management entry points for the CUDA Fortran runtime.

## Important APIs/data structures

- `CUFSetDefaultStream` sets the runtime default CUDA stream.
- `CUFGetDefaultStream` returns the current default stream.
- `CUFStreamSynchronize` synchronizes a specific stream.
- `CUFStreamSynchronizeNull` synchronizes the null/default CUDA stream path.
- `CUFStreamDestroy` destroys a CUDA stream.
- All stream APIs use `cudaStream_t` and are exposed with C ABI entry-name decoration.

## Control flow

Generated code or runtime services set or query the default stream, pass stream handles into kernel launch or allocation paths, synchronize when host/device visibility is required, and destroy streams when no longer needed.

## Dependencies

The header includes local CUDA `common.h`, descriptor constants, entry-name macros, and `cuda_runtime.h` for `cudaStream_t`.

## Integration points

- Allocator APIs associate streams with runtime objects and allocation operations.
- Kernel launch APIs accept stream pointers that may refer to the default stream.
- Allocatable, pointer, memory transfer, and descriptor synchronization operations use stream synchronization semantics.

## Risks

- CUDA headers are required wherever this public header is compiled.
- Default stream state is global runtime state and must be thread-safe in the implementation.
- Destroying a stream still in use by descriptors, allocations, or pending kernels can cause CUDA failures.
- Null stream behavior differs from explicit stream synchronization and must be selected carefully.

## Test/build signals

Tests should set/get the default stream, synchronize explicit and null streams, destroy streams after use, and verify stream use through allocation, transfer, and kernel launch paths in CUDA-enabled runtime tests.
