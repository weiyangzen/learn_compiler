# Research: sources/llvm-project/flang/include/flang/Runtime/ragged.h

## Purpose
Defines runtime data structures and allocation helpers for ragged arrays used as a generalized representation for non-rectangular array temporaries.

## Important APIs/Data Structures
- `RaggedArrayHeader` with `flags`, `bufferPointer`, and `extentPointer`.
- `RaggedArrayAllocate(void *header, bool isHeader, std::int64_t rank, std::int64_t elementSize, std::int64_t *extentVector)`.
- `RaggedArrayDeallocate(void *raggedArrayHeader)`.

## Control Flow
Allocation receives a header and either allocates a branch array of headers or a leaf data buffer for the supplied extents. Deallocation starts from the root header and recursively releases the whole ragged structure.

## Dependencies
Includes `entry-names.h` and `<cstdint>`.

## Integration Points
The header layout is mirrored in the compiler, so lowering can create and traverse ragged array structures while delegating allocation/deallocation to the runtime. It supports dependence-analysis-friendly mappings from iteration spaces to irregular buffers.

## Risks
Layout changes require compiler/runtime synchronization. Recursive allocation and sparse branch nodes make deallocation correctness important. Extent vectors must have the rank promised by flags and must not contain invalid negative extents.

## Test/Build Signals
Tests should cover empty headers, branch allocation, leaf allocation, nested ragged structures, sparse leaves, deallocation of partially allocated trees, and layout/static-size expectations shared with compiler lowering.
