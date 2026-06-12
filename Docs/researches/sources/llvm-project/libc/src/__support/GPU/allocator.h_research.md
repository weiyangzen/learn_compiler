# Research: sources/llvm-project/libc/src/__support/GPU/allocator.h

## Purpose
Declares GPU allocation entry points for libc device code.

## Important APIs/Data Structures
The header declares `gpu::allocate(uint64_t)`, `gpu::deallocate(void *)`, `gpu::reallocate(void *, uint64_t)`, and `gpu::aligned_allocate(uint32_t, uint64_t)`.

## Control Flow
There is no implementation control flow in this header.

## Dependencies
It depends on stdint proxy and config macros.

## Integration Points
GPU malloc/free/realloc/aligned allocation wrappers include this header and link against `allocator.cpp`.

## Risks
The API uses raw pointers and integer sizes without errno-style error reporting; failures are represented by null. Alignment is a 32-bit value, while size is 64-bit.

## Test/Build Signals
Build should verify the declarations link to GPU allocator definitions. Runtime tests should validate null failure semantics and alignment contract through public allocation wrappers.
