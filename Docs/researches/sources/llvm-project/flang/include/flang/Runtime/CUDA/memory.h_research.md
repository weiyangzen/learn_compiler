# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/memory.h

## Purpose

This header declares CUDA Fortran runtime entry points for raw memory allocation, freeing, descriptor memset, and data transfers between pointers, descriptors, constants, and globals.

## Important APIs/data structures

- `CUFMemAlloc` and `CUFMemFree` allocate and free memory by byte count and memory type.
- `CUFMemsetDescriptor` sets all data held by a descriptor to a repeated element value.
- `CUFDataTransferPtrPtr`, `CUFDataTransferPtrDesc`, `CUFDataTransferDescDesc`, `CUFDataTransferCstDesc`, `CUFDataTransferDescDescNoRealloc`, and `CUFDataTransferGlobalDescDesc` cover transfer combinations.
- Transfer APIs take a mode constant, source/destination pointers or descriptors, and optional source-location diagnostics.

## Control flow

Generated code requests memory with a memory-type constant, then uses transfer routines matching the available representation: raw pointer, descriptor, scalar constant descriptor, or global descriptor. The runtime implementation decodes mode to perform host-to-device, device-to-host, or device-to-device movement, potentially reallocating descriptor destinations except in the no-realloc variant.

## Dependencies

The header includes descriptor constants, entry-name macros, and `<cstddef>`. It shares mode constants with `common.h`, although this header only declares mode-accepting APIs.

## Integration points

- Higher-level allocatable and pointer allocation APIs build on these memory operations.
- Descriptor helpers provide address mapping and synchronization for descriptor transfer paths.
- CUDA parser and lowering can target these APIs for assignment and data movement in CUDA Fortran.
- Error reporting uses source-file and source-line parameters.

## Risks

- Transfer mode and argument shape must agree; the type system does not prevent passing a wrong mode.
- Descriptor-to-descriptor transfers may allocate or reallocate unless the no-realloc API is selected.
- Constant descriptor transfers require element size and shape correctness.
- Memory type passed to `CUFMemFree` must match the allocation type.

## Test/build signals

Tests should exercise each transfer combination in all valid directions, allocation/free for all memory types, descriptor memset for multiple element sizes, no-realloc descriptor transfers, global descriptor transfers, and CUDA error diagnostics with source locations.
