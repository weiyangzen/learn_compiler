# Research: sources/linux/tools/cgroup/memcg_slabinfo.py

## Purpose
`memcg_slabinfo.py` is a drgn script that prints slab cache statistics for a target memory cgroup, emulating the old cgroup v1 `memory.kmem.slabinfo` interface where possible.

## Important APIs/Data Structures
Important helpers include `find_memcg_ids()`, `detect_kernel_config()`, `slub_get_slabinfo()`, `cache_show()`, and `for_each_slab()`. Global `MEMCGS` maps cgroup inode IDs to `struct mem_cgroup` pointers. The script supports SLUB and detects shared slab pages through `struct obj_cgroup`.

## Control Flow
`main()` resolves the target cgroup inode to a memcg, detects allocator/configuration, prints a slabinfo header, and then either walks all slab folios to count objects belonging to the target objcg set or iterates per-memcg kmem caches directly. Each cache is rendered through `cache_show()`.

## Dependencies
It depends on drgn, kernel memory access, cgroup and slab debug symbols/BTF, SLUB structure layouts, and helpers for lists, pages, percpu data, and casts.

## Integration Points
The script bridges kernel slab internals to an administrative text interface for memory cgroup diagnostics.

## Risks
SLAB allocator is explicitly unsupported. Kernel structure field changes can break detection or counting. Walking every page can be expensive on large systems. Shared slab page accounting relies on low-bit tagging in `memcg_data`.

## Test/Build Signals
No build step exists. Runtime tests need drgn against a live or crash kernel, a valid cgroup path, and known slab activity. Expected output starts with the slabinfo-style header.
