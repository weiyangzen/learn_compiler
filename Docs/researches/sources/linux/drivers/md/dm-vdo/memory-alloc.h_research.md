# Research: sources/linux/drivers/md/dm-vdo/memory-alloc.h

## Purpose
`memory-alloc.h` declares and wraps VDO memory allocation APIs. It provides type-safe macros for object arrays and flexible-array structures, plus helpers for cache-aligned allocation, pointer forgetting, memory lifecycle, and usage reporting.

## Important APIs and Data Structures
- `vdo_allocate_memory()` is the underlying tracked allocator.
- `vdo_allocate(COUNT, WHAT, PTR)` computes `COUNT * sizeof(**PTR)` with overflow-safe `size_mul()`.
- `vdo_allocate_extended(COUNT, FIELD, WHAT, PTR)` computes flexible-array structure size with `struct_size()`.
- `vdo_allocate_cache_aligned()` requests `L1_CACHE_BYTES` alignment.
- `vdo_forget(ptr)` clears a pointer and returns its old value.
- Declarations cover nowait allocation, reallocation, string duplication, free, init/exit, allocation-thread registration, stats, and report logging.

## Control Flow
- Users normally call a macro rather than `vdo_allocate_memory()` directly, then release with `vdo_free()`.
- Ownership transfer uses `vdo_forget()` when passing a pointer to a destructor that invalidates it.
- Module setup/teardown calls `vdo_memory_init()` and `vdo_memory_exit()`.

## Dependencies
- Includes cache-line constants, IO page-size definitions, overflow helpers, `permassert`, and `thread-registry`.

## Integration Points
- Included broadly by VDO modules for consistent allocation, accounting, and cleanup idioms.
- Flexible-array allocations are used for structures such as zones, packer bins, priority tables, and io submitters.

## Risks
- The allocation macros rely on the caller passing a pointer-to-pointer with the expected type; incorrect pointer types can produce surprising size calculations.
- `vdo_forget()` mutates its argument and should not be used with expressions or fields where losing the pointer is not intended.

## Test/Build Signals
- Compile-time type checking and overflow helpers are key build signals.
- Tests should include typed allocation macro use for scalar arrays and flexible arrays, plus pointer-null behavior after `vdo_forget()`.
