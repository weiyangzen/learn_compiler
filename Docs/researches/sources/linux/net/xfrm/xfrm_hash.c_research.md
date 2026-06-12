# Research: sources/linux/net/xfrm/xfrm_hash.c

## Purpose
`xfrm_hash.c` provides common allocation and free helpers for XFRM hash tables. It chooses between slab, vmalloc, and page allocation according to table size and the global `hashdist` setting.

## Important APIs/data structures
- `xfrm_hash_alloc(unsigned int sz)` returns zeroed storage for hash buckets.
- `xfrm_hash_free(struct hlist_head *n, unsigned int sz)` frees storage using the matching allocator.
- The allocated storage holds `struct hlist_head` buckets declared by callers.

## Control flow
Small tables up to one page use `kzalloc()`. Larger tables use `vzalloc()` when `hashdist` is set, otherwise `__get_free_pages()` with `__GFP_ZERO`. Freeing mirrors the same size and `hashdist` decision.

## Dependencies
The file depends on kernel memory allocation APIs, `hashdist`, page order calculation, and declarations in `xfrm_hash.h`.

## Integration points
XFRM state and policy tables use these helpers when sizing hash buckets for address, SPI, selector, or index lookups. The helpers centralize allocation policy but do not own hash semantics.

## Risks
Callers must pass the same byte size to free that they used for allocation. `hashdist` must be consistent between allocation and free for a given table. Large contiguous page allocation can fail when `hashdist` is false, while vmalloc has different memory locality.

## Test/build signals
Build as part of `CONFIG_XFRM`. Runtime signals include successful allocation at small and large table sizes, correct zero-initialized buckets, and clean teardown of state/policy hash tables without allocator mismatch warnings.
