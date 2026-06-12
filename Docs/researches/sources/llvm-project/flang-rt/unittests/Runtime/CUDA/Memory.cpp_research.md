# Research: sources/llvm-project/flang-rt/unittests/Runtime/CUDA/Memory.cpp

## Purpose
Tests CUDA memory allocation/free and data-transfer entry points, including pointer-to-pointer transfers, descriptor-to-descriptor transfers, unallocated destination allocation, strided descriptors, and leading slices.

## Important APIs/data structures
Uses `RTNAME(CUFMemAlloc)`, `RTNAME(CUFMemFree)`, `RTNAME(CUFDataTransferPtrPtr)`, `RTNAME(CUFDataTransferDescDesc)`, `Descriptor`, `StaticDescriptor`, `MakeArray`, allocator index `kDeviceAllocatorPos`, and direction constants `kHostToDevice`/`kDeviceToHost`.

## Control flow
Tests allocate device memory, copy a scalar host value to device and back, handle zero-byte allocation, transfer full descriptor arrays, transfer to an initially unallocated device descriptor, and copy strided or sliced descriptors while preserving untouched sentinel values around skipped elements.

## Dependencies
Depends on CUDA runtime, local runtime test tools, GoogleTest, allocator registry, terminator support, CUDA allocator/common/descriptor APIs, and allocatable APIs.

## Integration points
Built into `FlangCufRuntimeTests`; validates memory movement primitives used by CUDA Fortran lowering and runtime descriptor transfers.

## Risks
Requires CUDA runtime availability. Stride and slice tests are sensitive to descriptor byte-stride setup and sentinel initialization. One test name contains `Tramsfer`, which is harmless but may affect name-based filtering.

## Test/build signals
Expected signals are successful CUDA allocation/copy/free operations and exact host-side data values after round-trip transfers.
