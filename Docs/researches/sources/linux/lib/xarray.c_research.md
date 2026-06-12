# Research: sources/linux/lib/xarray.c

## Purpose
`xarray.c` implements the kernel XArray: an RCU-aware, radix-tree-derived indexed pointer store with marks, allocation helpers, multi-index entries, range stores, and iteration support. It is a general-purpose sparse array used by many kernel subsystems for ID allocation and indexed object lookup.

## Important APIs and Data Structures
- Advanced state APIs: `xas_load()`, `xas_store()`, `xas_nomem()`, `xas_create_range()`, `xas_pause()`, `xas_find()`, `xas_find_marked()`, `xas_find_conflict()`, `__xas_prev()`, and `__xas_next()`.
- Mark APIs: `xas_get_mark()`, `xas_set_mark()`, `xas_clear_mark()`, `xas_init_marks()`, `__xa_set_mark()`, `__xa_clear_mark()`, `xa_get_mark()`, `xa_set_mark()`, and `xa_clear_mark()`.
- Simple public APIs: `xa_load()`, `xa_store()`, `__xa_store()`, `xa_erase()`, `__xa_erase()`, `__xa_cmpxchg()`, `__xa_insert()`, `xa_find()`, `xa_find_after()`, `xa_extract()`, and `xa_destroy()`.
- Allocation APIs: `__xa_alloc()` and `__xa_alloc_cyclic()` use `XA_FREE_MARK` to find available IDs.
- Multi-index APIs under `CONFIG_XARRAY_MULTI`: `xas_split_alloc()`, `xas_split()`, `xas_try_split_min_order()`, `xas_try_split()`, `xa_store_range()`, `xas_get_order()`, and `xa_get_order()`.
- Core structures come from `linux/xarray.h`: `struct xarray`, `struct xa_state`, `struct xa_node`, marks, special internal entries, siblings, retry entries, and zero entries.

## Control Flow
Lookup starts with `xas_start()`, descends through `xa_node` levels with `xas_descend()`, and returns either an entry, an internal retry/sibling/zero entry, NULL, or an error state. Stores call `xas_create()` to expand the tree as needed, allocate missing nodes, handle root storage, and then replace slots through `xas_store()`. Node counts, value counts, RCU replacement, marks, sibling entries, and subtree freeing are updated during the store path.

Deletion stores NULL, clears marks, frees empty subtrees with `xas_free_nodes()`, deletes empty nodes via `xas_delete_node()`, and shrinks single-child roots with `xas_shrink()`. Iteration walks forward/backward through node offsets and parents, while marked iteration prunes unmarked subtrees by consulting per-node mark bitmaps. Allocation helpers search `XA_FREE_MARK`, store the entry, clear the free mark, and support cyclic wraparound through `XA_FLAGS_ALLOC_WRAPPED`.

## Dependencies
The file depends on `linux/xarray.h`, bitmap helpers, RCU, slab allocation via `radix_tree_node_cachep`, list invariants, export support, and the local `radix-tree.h` compatibility layer. It uses XArray locking variants encoded in `xa_flags`: normal, IRQ, and bottom-half locking.

## Integration Points
XArray is a shared infrastructure layer. Callers use the unlocked `__xa_*` variants while holding the XArray lock, or the public `xa_*` variants for lock-managed operations. RCU readers can use `xa_load()` and find/extract helpers. The workingset/test path can remove nodes through `xa_delete_node()`. ID allocators depend on `XA_FLAGS_ALLOC`/`XA_FREE_MARK` behavior.

## Risks
- Locking discipline is critical: advanced `xas_*` operations often expect xa_lock or RCU read lock depending on context.
- Internal entries, sibling entries, retry entries, zero entries, and value entries are encoded pointer values; storing unsupported internal entries can break invariants.
- Mark propagation must stay consistent with node counts and tree expansion/shrink, or marked iteration and ID allocation can miss entries.
- Memory allocation failures are represented in `xa_state`; callers must follow the `xas_nomem()`/retry protocol for progress.
- The subset source shows duplicated fragments in several regions, which is a build-risk signal and should be caught by compilation.

## Test/Build Signals
- Build should cover configs with and without `CONFIG_XARRAY_MULTI` and with `XA_DEBUG`.
- Tests should exercise root entries, deep expansion, shrink on delete, RCU retry entries, range stores, multi-index split paths, mark set/clear propagation, marked iteration, free-mark allocation, cyclic allocation wraparound, concurrent RCU readers, and destroy/freeing behavior.
