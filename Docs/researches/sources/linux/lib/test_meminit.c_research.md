# Research: sources/linux/lib/test_meminit.c

## Purpose

`test_meminit.c` validates memory initialization behavior across page allocation, `kmalloc()`, `vmalloc()`, and slab caches. It checks whether freed memory is zeroed on reallocation where expected, whether constructors remain intact, and whether `SLAB_TYPESAFE_BY_RCU` caches preserve object contents as required.

## Important APIs and Data Structures

- `GARBAGE_INT` and `GARBAGE_BYTE` mark memory before free.
- `count_nonzero_bytes()` detects uninitialized or uncleared bytes.
- `fill_with_garbage()` and `fill_with_garbage_skip()` poison allocations while optionally preserving constructor bytes.
- `test_ctor()` writes `CTOR_PATTERN` to the first word of slab objects.
- `bulk_array[BULK_SIZE]` supports slab bulk allocation checks.
- APIs under test include `alloc_pages()`, `__free_pages()`, `kmalloc()`, `vmalloc()`, `kmem_cache_create()`, `kmem_cache_alloc()`, `kmem_cache_alloc_bulk()`, `kmem_cache_free_bulk()`, and `SLAB_TYPESAFE_BY_RCU`.

## Control Flow

`test_meminit_init()` runs four suites. `test_pages()` allocates every page order, poisons and frees it, then reallocates and counts nonzero bytes. `test_kvmalloc()` repeats that pattern for power-of-two `kmalloc()` and `vmalloc()` sizes. `test_kmemcache()` creates caches across size and flag combinations, testing constructors, RCU-safe caches, zeroed allocations, and bulk allocation. `test_rcu_persistent()` specifically verifies that data in RCU-safe slab objects can survive reuse of the same object. Each helper increments local and total failure counts and the module returns `-EINVAL` if any failures are observed.

## Dependencies

The module depends on memory management, slab, string, vmalloc, and module infrastructure. The expected results are highly dependent on kernel memory-init configuration and allocator semantics.

## Integration Points

This is a module-init self-test for allocator hardening and initialization policies. It integrates with page allocator, slab allocator variants, vmalloc, RCU read-side protection, and bulk slab APIs.

## Risks

The test assumes a policy where relevant allocations are zeroed after prior free; configurations without matching memory initialization behavior will fail by design. RCU-safe slab tests intentionally inspect freed objects inside an RCU read-side critical section, which is valid for the tested cache type but fragile if cache flags change. Allocation failure is counted as test failure, so low-memory systems can produce false negatives.

## Test and Build Signals

Each suite logs either all tests passed or a failure count. The final init return is `0` only when every suite records zero failures; otherwise it returns `-EINVAL`. Build success requires allocator APIs and flags used by this kernel version.
