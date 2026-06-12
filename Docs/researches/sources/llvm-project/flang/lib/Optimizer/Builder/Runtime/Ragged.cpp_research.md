# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Ragged.cpp

## Purpose

`Ragged.cpp` emits runtime calls that allocate and deallocate ragged-array runtime storage. It also prepares a heap buffer containing extents for allocation.

## Important APIs and Data Structures

- `fir::runtime::genRaggedArrayAllocate` receives a ragged header, an `asHeaders` mode flag, element size, and an extent range.
- `fir::runtime::genRaggedArrayDeallocate` receives a ragged header and emits the deallocation call.
- Important FIR structures include the ragged header tuple, its buffer pointer field, a heap-allocated `fir::SequenceType` of i64 extents, and runtime calls `RaggedArrayAllocate` and `RaggedArrayDeallocate`.

## Control Flow

Allocation first computes the header buffer-pointer coordinate and loads the current heap pointer. It emits an `if` guarded by `builder.genIsNullAddr(heap)`, so allocation only runs when the header has no buffer. Inside the branch it converts `asHeaders` and rank to runtime integer values, allocates an i64 extent buffer, stores each converted extent into that buffer, builds runtime arguments, and calls `RaggedArrayAllocate`.

Deallocation is direct: it resolves `RaggedArrayDeallocate`, adapts the header argument, and emits the call.

## Dependencies

The file depends on `Ragged.h`, FIR builder utilities, `RTBuilder.h`, and `flang/Runtime/ragged.h`. It also relies on FIR tuple, sequence, reference, coordinate, load, store, allocation, and null-address helpers.

## Integration Points

This code is used by lowering paths that build ragged array descriptors/headers and need runtime-managed backing storage. It integrates compile-time FIR header layout knowledge with runtime allocation routines.

## Risks

The allocation code assumes the buffer pointer is tuple element index one in the header. A header layout change would silently break the coordinate logic. The heap extent buffer is passed to the runtime, so ownership and lifetime must match the runtime contract. Allocation is skipped if the header already has storage, making correct initialization of the header important.

## Test and Build Signals

Build signals include type correctness for tuple coordinate access and runtime symbol lookup. Test signals include ragged array allocation with varying rank/extents, repeated allocation attempts that do not double-allocate, deallocation after allocation, and runtime memory checks for the extent buffer and header buffer pointer.
