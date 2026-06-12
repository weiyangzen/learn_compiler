# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/allocation_guard.h

## Purpose
Defines an RAII guard for allocator-owned raw storage that should be deallocated unless ownership is explicitly released.

## Important APIs/Data Structures
`__allocation_guard<Alloc>` stores an allocator, pointer, and allocation count. Important members are the allocating constructor, move constructor/assignment, destructor, `__get()`, and `__release_ptr()`.

## Control Flow
Construction converts/stores the allocator and immediately allocates `n` elements through `allocator_traits`. Destruction calls `__destroy()`, which deallocates only if a pointer remains. Moving transfers allocator state, pointer, and count while nulling the source; `__release_ptr()` returns the pointer and prevents guard deallocation.

## Dependencies
Depends on `addressof`, `allocator_traits`, `move`, and `cstddef`, plus exception-safety expectations from allocator operations.

## Integration Points
Used by shared pointer and container construction paths that allocate control blocks or element storage before all subsequent construction steps have succeeded.

## Risks
Move assignment must avoid double deallocation and preserve allocator correctness. Releasing the pointer transfers responsibility to the caller, so every successful release must be paired with later deallocation through the same allocator/count.

## Test/Build Signals
Build signals are use with stateful and fancy-pointer allocators. Test signals include exception cleanup after allocation, release preventing cleanup, move transfer behavior, zero-sized allocations where supported, and allocator state preservation.
