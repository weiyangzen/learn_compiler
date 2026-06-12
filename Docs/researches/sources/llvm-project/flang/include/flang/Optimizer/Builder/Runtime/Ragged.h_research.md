# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Ragged.h

## Purpose
`Runtime/Ragged.h` declares builder helpers for runtime allocation and deallocation of ragged array data structures. Ragged arrays are used to cache irregular data such as mask evaluations.

## Important APIs/Data Structures
The APIs are `genRaggedArrayAllocate` and `genRaggedArrayDeallocate`. Allocation receives a heap header, a flag indicating whether elements are headers, an element size in bytes, and a value range of `i64` extents. Deallocation receives the header.

## Control Flow
Lowering computes extents and element size, allocates or references a ragged header, and calls `genRaggedArrayAllocate`. The allocation runtime initializes the header only when the extents vector has rank at least one and all extents are positive. Cleanup later emits `genRaggedArrayDeallocate`.

## Dependencies
The header forward declares MLIR location/value/range and `fir::FirOpBuilder`. It pairs with `FIRBuilder.h`'s `getRaggedArrayHeaderType` helper.

## Integration Points
This runtime support integrates with array expression and mask lowering that need ragged temporary storage. It is also connected to FIR tuple header typing declared in the builder helpers.

## Risks
Extent values must be `i64` and element size is bytes, not bits. Cleanup must be emitted on all paths that allocate. Allocation conditions for non-positive extents need to match callers' assumptions.

## Test/Build Signals
Tests should cover masked array expressions or transformations that allocate ragged headers, including zero-size dimensions and cleanup paths. FileCheck can verify allocate/deallocate runtime calls and `i64` extent preparation.
