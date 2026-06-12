# Research: sources/linux/mm/hugetlb_sysfs.c

## Purpose
`hugetlb_sysfs.c` exposes HugeTLB hstate controls and counters through sysfs. It creates global `/sys/kernel/mm/hugepages/hugepages-<size>kB` directories, optional demotion controls, and NUMA per-node hugepage directories with node-specific counters and resizing.

## Important APIs/data structures
- `hugepages_kobj` is the global `mm/hugepages` kobject.
- `hstate_kobjs[]` maps each hstate index to its global sysfs kobject.
- `struct node_hstate` and `node_hstates[]` map node devices to per-node hugepage kobjects when `CONFIG_NUMA` is enabled.
- Attribute helpers expose `nr_hugepages`, optional `nr_hugepages_mempolicy`, `nr_overcommit_hugepages`, `free_hugepages`, `resv_hugepages`, `surplus_hugepages`, `demote`, and `demote_size`.
- `kobj_to_hstate()` and `kobj_to_node_hstate()` translate a sysfs kobject back to an hstate and optional node id.
- `hugetlb_sysfs_add_hstate()` creates one hstate directory and attaches the appropriate attribute group.
- `hugetlb_register_node()` and `hugetlb_unregister_node()` attach or detach per-node HugeTLB directories.
- `hugetlb_sysfs_init()` creates global hstate directories and registers node directories.

## Control flow
Reads identify whether the kobject is global or per-node, then return the corresponding hstate counter. `nr_hugepages` writes parse a count and call `__nr_hugepages_store_common()` with either `NUMA_NO_NODE` or a node id. The mempolicy variant passes `obey_mempolicy=true`. Overcommit writes parse and update `nr_overcommit_huge_pages` under `hugetlb_lock`, rejecting gigantic hstates without runtime support.

Demotion writes parse a number of pages, select a node mask, lock the source hstate resize mutex, then repeatedly check free unreserved pages and call `demote_pool_huge_page()` under `hugetlb_lock`. `demote_size` reads the current target size and writes validate that the requested target hstate exists, is at least base HugeTLB page order, and is smaller than the source hstate before updating `h->demote_order`.

Initialization creates the global `hugepages` kobject under `mm_kobj`, adds each hstate directory and base attributes, adds demotion attributes only when `h->demote_order` is set, marks sysfs initialized for NUMA, and registers hugepage directories under all online node devices.

## Dependencies
The file depends on sysfs/kobject APIs, node device registration, `mm_kobj`, hstate arrays and counters, `hugetlb_lock`, hstate resize locks, demotion support in `hugetlb.c`, nodemask helpers, NUMA configuration, page isolation headers, and vmemmap/demotion constraints from the core.

## Integration points
`hugetlb_init()` calls `hugetlb_sysfs_init()`. Pool-size writes flow into `__nr_hugepages_store_common()` in `hugetlb.c`, and demotion writes call `demote_pool_huge_page()`. Node hotplug or node-device setup calls `hugetlb_register_node()` and `hugetlb_unregister_node()` to keep per-node sysfs state aligned with node devices.

## Risks
Sysfs kobject lookup ends in `BUG()` if an unknown per-node kobject is passed, so registration arrays must stay consistent. Demotion attributes are created only for hstates with a nonzero demote order; later `demote_size` changes alter behavior but do not create missing attribute groups. Per-node resizing adjusts global counts inside the common core helper, so callers must understand that node writes can change global pool size. Overcommit and resizing reject unsupported gigantic no-runtime hstates.

## Test/build signals
Runtime signals include global hstate directories for every hstate, correct values in free/reserved/surplus counters, successful writes to `nr_hugepages`, mempolicy-aware resizing on NUMA builds, per-node directories under node devices, demotion success or expected failures via `demote`, and cleanup/recreation through node unregister/register. Build signals depend on `CONFIG_NUMA` and the demotion-capable hstate setup performed by the core.
