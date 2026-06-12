# Research: sources/linux/mm/zsmalloc.c

## Purpose

`zsmalloc.c` implements the zsmalloc compressed-object allocator. It stores small compressed objects in chains of one or more physical pages called zspages, tracks fullness by size class, supports object handles, optional migration/compaction, shrinker-triggered defragmentation, and optional debugfs statistics.

## Important APIs/Data Structures

- Public allocator API: `zs_create_pool()`, `zs_destroy_pool()`, `zs_malloc()`, `zs_free()`, `zs_obj_read_begin()`, `zs_obj_read_end()`, `zs_obj_read_sg_begin()`, `zs_obj_read_sg_end()`, `zs_obj_write()`, `zs_compact()`, `zs_get_total_pages()`, `zs_lookup_class_index()`, `zs_huge_class_size()`, and `zs_pool_stats()`.
- Core structures: `struct zs_pool`, `struct size_class`, `struct zspage`, `struct zspage_lock`, `struct link_free`, and `struct zs_size_stat`.
- Object encoding: handles point to heap records containing encoded object locations; object values combine PFN and object index.
- Fullness model: `enum fullness_group` bins zspages from empty through 100% used.
- Caches: `handle_cachep` for handles and `zspage_cachep` for zspage metadata.
- Migration hooks: `zsmalloc_mops` with `zs_page_isolate()`, `zs_page_migrate()`, and `zs_page_putback()`.

## Control Flow

Pool creation builds a table of size classes from maximum to minimum size, merging adjacent classes with identical page-chain characteristics. Allocation chooses a class, finds a partly used zspage if possible, or allocates a new chain of zpdescs. `obj_malloc()` removes an object from the zspage freelist, records the object location in the handle, and moves the zspage to the correct fullness list.

Freeing resolves the handle back to a zspage and class under `pool->lock` and `class->lock`, returns the object to the freelist, updates statistics, and frees empty zspages if page locks can be acquired. If they cannot be acquired in atomic free context, deferred work later frees empty zspages.

Read/write APIs lock the zspage for reading to block migration, then map one or two pages depending on whether an object crosses a page boundary. Compaction isolates sparse source zspages and fuller destination zspages, copies live objects, updates handles, and frees emptied zspages. The shrinker invokes `zs_compact()` as reclaim pressure asks for pages.

## Dependencies

The allocator depends on `zpdesc.h`, page allocation, kmap-local APIs, slab caches, spinlocks/rwlocks, scatterlists, shrinkers, debugfs, workqueues, compaction and movable page operations, and VM zone accounting (`NR_ZSPAGES`). It is used by compressed-memory clients such as zswap.

## Integration Points

Clients allocate opaque handles with `zs_malloc()` and must use zsmalloc read/write helpers rather than dereferencing storage directly. The kernel shrinker infrastructure can compact pools through registered shrinkers. Page migration can migrate zsmalloc pages through `set_movable_ops(&zsmalloc_mops, PGTY_zsmalloc)`. Optional debugfs exposes per-class pool stats under `zsmalloc/<pool>/classes`.

## Risks

Lock ordering is explicitly documented and critical: page lock, pool lock, class lock, then zspage lock. Handle encoding depends on PFN and object-index bit budgets. Object copies must handle page-boundary crossings and local-kmap unmap order. Migration has a noted TODO around zspage destruction while isolated. Huge zspages store handles differently from regular zspages. A failed shrinker registration is tolerated, so compaction availability should not be assumed by clients.

## Test/Build Signals

Build coverage depends on `CONFIG_ZSMALLOC`, `CONFIG_COMPACTION`, and `CONFIG_ZSMALLOC_STAT`. Runtime signals include `nr_zspages` in `/proc/vmstat`, debugfs `zsmalloc` class reports, shrinker compaction activity, and warnings from `VM_BUG_ON`, `WARN_ON`, or non-empty fullness lists during `zs_destroy_pool()`.
