# Research: sources/llvm-project/flang-rt/lib/cuda/memory.cpp

## Purpose

`memory.cpp` implements CUDA raw allocation/free and descriptor/pointer data-transfer entry points, including a `cudaMemcpy2D` optimization for compatible strided descriptors.

## Important APIs/Data Structures

Key APIs include `CUFMemAlloc`, `CUFMemFree`, `CUFMemsetDescriptor`, `CUFDataTransferPtrPtr`, `CUFDataTransferPtrDesc`, `CUFDataTransferDescDesc`, and `CUFDataTransferCstDesc`. Internal helpers include `Memcpy2DLayout`, `GetMemcpy2DLayout`, `GetContiguousLeadingBytes`, `GetMemcpy2DWidthBytes`, `DoMemcpy2D`, and `GetMemcpyKind`.

## Control Flow

Raw allocation selects device, managed/unified, or pinned CUDA allocation. Pointer-to-pointer transfers call synchronous `cudaMemcpy`. Descriptor-to-descriptor transfers allocate the destination if needed, special-case contiguous truncating copies, try `cudaMemcpy2D` for fixed-pitch layouts, then fall back to generic runtime assignment with CUDA memmove callbacks.

## Dependencies

It depends on CUDA memory/common/descriptor/memmove headers, runtime assignment, descriptors, environment settings, `Terminator`, optional support, and CUDA memory APIs.

## Integration Points

Lowered CUDA Fortran data-transfer statements use these entries to move scalar/array data between host and device descriptors while preserving Fortran descriptor semantics.

## Risks

Some directions are explicitly unimplemented and crash. Host-to-host copy mode is unsupported here. The 2D layout recognizer must compute pitches and widths correctly for strided arrays. Destination auto-allocation ignores async allocation.

## Test/Build Signals

Build signals are CUDA runtime linkage. Tests should cover all supported memory types, null/zero-byte allocation, contiguous and strided descriptor transfers, 2D-copy fallback behavior, unsupported transfer diagnostics, and managed-device mode.
