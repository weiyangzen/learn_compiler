# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/allocator_destructor.h

## Purpose
Provides a small function object that deallocates allocator-owned storage, commonly for use as a cleanup deleter.

## Important APIs/Data Structures
`__allocator_destructor<Alloc>` stores an allocator reference and size. Its `operator()(pointer)` calls `allocator_traits<Alloc>::deallocate` with the stored allocator and size.

## Control Flow
A caller constructs the deleter with the allocator and allocation size, attaches it to a guard/unique pointer-like owner, and if cleanup is needed the function call operator deallocates the pointer.

## Dependencies
Depends on `__config` and `allocator_traits`; pointer and size types are taken from the traits layer.

## Integration Points
Used in memory construction paths where allocated raw storage must be released by a generic RAII owner if later object construction fails.

## Risks
The stored allocator is a reference, so it must outlive the deleter. The stored size must match the original allocation count, especially for allocators that track allocation sizes.

## Test/Build Signals
Build signals are instantiation with custom allocator pointer and size types. Test signals include cleanup after exceptions, stateful allocator deallocation, fancy-pointer deallocation, and no cleanup after ownership transfer.
