# Research: sources/llvm-project/libcxx/include/__memory/allocator_destructor.h

## Purpose
Provides a small callable deleter that deallocates memory through an allocator.

## Important APIs/Data Structures
`__allocator_destructor<_Alloc>` stores `_Alloc&` and a size, exposes allocator `pointer` and `size_type`, and implements `operator()(pointer)`.

## Control Flow
Calling the object invokes `allocator_traits<_Alloc>::deallocate(alloc, p, size)`.

## Dependencies
Depends on `allocator_traits`.

## Integration Points
Useful as a deleter for temporary ownership wrappers around allocator-allocated memory.

## Risks
The stored allocator is a reference; it must outlive the destructor object. The size must match the original allocation contract.

## Test/Build Signals
Signals include custom allocator deallocation tracking, pointer typedef support, and no-throw invocation assumptions.
