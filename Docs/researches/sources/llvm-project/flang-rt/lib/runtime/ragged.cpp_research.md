# Research: sources/llvm-project/flang-rt/lib/runtime/ragged.cpp

## Purpose
`ragged.cpp` implements allocation and recursive deallocation for runtime ragged array headers.

## Important APIs/Data Structures
Key APIs are internal `RaggedArrayAllocate`, internal `RaggedArrayDeallocate`, and C entry points `RTDEF(RaggedArrayAllocate)` and `RTDEF(RaggedArrayDeallocate)`. The main data structure is `RaggedArrayHeader`, whose `flags` encode rank and whether the buffer contains child headers.

## Control Flow
Allocation validates a header and nonzero rank, multiplies extents to compute element count, stores flags and extent pointer, chooses element size or child-header size, allocates and zeroes the buffer, and returns the header. Deallocation checks rank, recursively deallocates child headers when the indirection flag is set, frees the buffer and extent vector, and clears flags.

## Dependencies
The file includes public ragged declarations, runtime tools for allocation/memset support, and `<cstdlib>` for deallocation.

## Integration Points
Compiler/runtime code that represents ragged arrays calls these C entry points. Nested ragged structures rely on the recursive deallocation path.

## Risks
Extent multiplication can overflow before conversion to `std::size_t`, and allocation returns `nullptr` for nonpositive computed sizes. Ownership of `extentVector` is transferred because deallocation frees it. Recursive deallocation depends on correct flags and extents.

## Test/Build Signals
Tests should cover simple allocation/deallocation, nested header arrays, zero or negative extents, rank encoding in flags, extent-vector ownership, and repeated deallocation safety expectations.
