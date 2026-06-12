# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/builtin_new_allocator.h

## Purpose
Defines an internal allocator that obtains storage directly from builtin global new/delete operations.

## Important APIs/Data Structures
`__builtin_new_allocator` is a non-templated helper. It defines `__builtin_new_deleter`, `__holder_t` as `unique_ptr<void, __builtin_new_deleter>`, `__allocate_bytes`, `__deallocate_bytes`, `__allocate_type<T>`, and `__deallocate_type<T>`.

## Control Flow
`__allocate_bytes` calls `std::__libcpp_allocate(size, align)` and returns a unique-pointer holder whose deleter remembers the byte size and alignment. Typed helpers multiply `n * sizeof(T)` and use `_LIBCPP_ALIGNOF(T)`. Deallocation goes through `std::__libcpp_deallocate` with the same size/alignment pair.

## Dependencies
Depends on libc++ configuration, `unique_ptr` for the allocation holder, `cstddef`, and `<new>`/libc++ low-level allocation helpers.

## Integration Points
Used by implementation objects such as control blocks or buffers that need allocator-shaped code paths while still using the built-in allocation family.

## Risks
Size overflow, over-alignment, and sized-delete availability are platform-sensitive. It must match the same allocation/deallocation family to avoid heap corruption.

## Test/Build Signals
Build signals are instantiation in smart-pointer and container internals. Test signals include allocation failure propagation, oversized allocation rejection, deallocation with correct size, over-aligned types, and no dependency on user allocator state.
