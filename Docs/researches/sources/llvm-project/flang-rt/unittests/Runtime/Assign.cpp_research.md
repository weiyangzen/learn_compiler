# Research: sources/llvm-project/flang-rt/unittests/Runtime/Assign.cpp

## Purpose
Tests `RTNAME(CopyInAssign)`, the runtime helper that creates a contiguous copy-in descriptor for assignment from possibly non-contiguous source data.

## Important APIs/data structures
Uses `MakeArray`, `StaticDescriptor`, `Descriptor`, `RTNAME(CopyInAssign)`, and descriptor dimension stride manipulation.

## Control flow
The test first copies a contiguous 2x3 integer array and validates allocation, contiguity, type, element size, bounds, extents, and byte contents. It then creates a rank-1 source, modifies its byte stride to model every-other-element access, calls copy-in assignment, and verifies the contiguous result contains the strided values.

## Dependencies
Includes public assign API, local test tools, GoogleTest, and `<vector>`.

## Integration points
Included in `RuntimeTests`; validates descriptor copy behavior used by assignment lowering when temporaries are required.

## Risks
The test focuses on integer descriptors and rank 1/2 cases. Other type categories, character assignment, polymorphism, and overlap behavior need separate coverage.

## Test/build signals
Passes when copied descriptors are allocated and byte-for-byte contents match expected contiguous storage.
