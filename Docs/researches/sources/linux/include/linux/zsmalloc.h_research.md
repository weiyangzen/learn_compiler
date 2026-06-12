# Research: sources/linux/include/linux/zsmalloc.h

## Purpose
This header declares the zsmalloc compressed-object allocator interface. zsmalloc provides pools that store variable-sized objects densely across pages and return opaque handles instead of stable direct pointers, making it suitable for compressed memory users such as zram and related swap/cache paths.

## Important APIs/Data Structures
`struct zs_pool` is opaque and represents one allocator pool. `struct zs_pool_stats` currently exposes `pages_compacted`, the number of pages freed through migration/compaction. `zs_create_pool()` and `zs_destroy_pool()` manage pool lifetime. Allocation APIs are `zs_malloc()` and `zs_free()`, where allocations return an unsigned long handle. Introspection and maintenance APIs include `zs_huge_class_size()`, `zs_get_total_pages()`, `zs_compact()`, `zs_lookup_class_index()`, and `zs_pool_stats()`. Object access APIs are `zs_obj_read_begin()`, `zs_obj_read_end()`, `zs_obj_read_sg_begin()`, `zs_obj_read_sg_end()`, and `zs_obj_write()`. `zsmalloc_mops` exports movable operations for memory migration.

## Control Flow
Callers create a pool, allocate objects by size and GFP flags with an optional NUMA node, and receive handles. Because objects may span or move between pages, callers read by beginning an access operation into either a local copy buffer or a scatterlist, consuming the returned mapped memory or scatterlist view, and then ending the read. Writes copy supplied memory into the object represented by the handle. Maintenance code can compact a pool to migrate objects and free pages, then query statistics or total page usage. Pool destruction must occur after all handles have been freed or otherwise invalidated by the caller.

## Dependencies
The header includes `linux/types.h` and forward-declares `struct scatterlist`. It relies on GFP allocation flags, NUMA node identifiers, atomic counters, the kernel memory migration framework through `struct movable_operations`, and implementation code that maps opaque handles to physical storage.

## Integration Points
Compressed-memory subsystems use zsmalloc as a storage backend for compressed pages or objects where direct pointer stability is less important than density. Scatterlist read support integrates with I/O or decompression paths that can consume fragmented memory. `zsmalloc_mops` lets the core memory-management migration machinery compact allocator pages.

## Risks
Handles are not normal pointers; dereferencing or caching mapped object addresses outside the begin/end window is invalid. Callers must match read begin/end calls, especially scatterlist variants, to avoid stale mappings or pinned resources. Object sizes should be checked against class and huge-class behavior because inefficient size choices can waste pages. Pool compaction can move objects, so any code assuming physical stability across operations is unsafe. NUMA node and GFP choices affect allocation success and reclaim behavior.

## Test/Build Signals
Build signals include zram or other zsmalloc users, memory migration support, and scatterlist-consuming paths. Runtime signals include allocate/free cycles across size classes, huge-class boundary behavior, read/write data integrity, scatterlist read correctness, compaction freeing pages and incrementing `pages_compacted`, total-page accounting, class-index lookup, and safe teardown with no live handles.
