# Research: sources/linux/mm/hugetlb.c

## Purpose
`hugetlb.c` is the core HugeTLB implementation. It owns huge page hstate registration, boot-time and runtime pool sizing, reservation maps, subpool accounting, allocation/freeing of hugetlb folios, mmap/fault handling, PMD sharing, migration/isolation hooks, memory hotplug dissolve paths, and the exported VM operations used by hugetlb mappings.

## Important APIs/data structures
- Global hstate state: `hstates[]`, `hugetlb_max_hstate`, `default_hstate_idx`, per-hstate counters, free lists, active lists, resize locks, and demotion order.
- Global locks: `hugetlb_lock` protects pool lists and counters; `hugetlb_fault_mutex_table` serializes faults for the same mapping/index to avoid duplicate allocation and false OOM/SIGBUS.
- Reservation structures: `struct resv_map` tracks reserved huge page offsets with `struct file_region` intervals, cached descriptors, in-progress additions, a lock, and optional hugetlb cgroup uncharge metadata.
- Private mapping flags: `HPAGE_RESV_OWNER` and `HPAGE_RESV_UNMAPPED` are encoded in low bits of `vm_private_data` for MAP_PRIVATE reservation ownership and failed-COW child handling.
- Subpool helpers: `hugepage_new_subpool()`, `hugepage_put_subpool()`, `hugepage_subpool_get_pages()`, and `hugepage_subpool_put_pages()` enforce hugetlbfs minimum/maximum page quotas.
- Pool helpers: `add_hugetlb_folio()`, `remove_hugetlb_folio()`, `free_huge_folio()`, `alloc_hugetlb_folio()`, `alloc_hugetlb_folio_nodemask()`, `alloc_hugetlb_folio_reserve()`, `dissolve_free_hugetlb_folio()`, and `demote_pool_huge_page()`.
- VM interfaces: `hugetlb_vm_ops`, `copy_hugetlb_page_range()`, `move_hugetlb_page_tables()`, `unmap_hugepage_range()`, `hugetlb_fault()`, `hugetlb_change_protection()`, `hugetlb_reserve_pages()`, and `hugetlb_unreserve_pages()`.

## Control flow
Initialization stores early `hugepages=`, `hugepagesz=`, and `default_hugepagesz=` arguments, parses them once valid sizes are available, creates hstates with `hugetlb_add_hstate()`, allocates bootmem or buddy-backed folios, gathers preallocated gigantic pages, reports hstates, and initializes sysfs, cgroups, sysctl, and fault mutexes from `hugetlb_init()`.

Reservation flow starts with `region_chg()` counting missing intervals and caching descriptors, then `region_add()` commits shared reservations or private-map consumed reservations. `region_abort()` unwinds uncommitted changes, while `region_del()` trims, splits, deletes, and cgroup-uncharges intervals. Private mappings invert map meaning: no interval means the original reservation still exists, while an interval means it was consumed.

Allocation flow in `alloc_hugetlb_folio()` checks VMA reservation state, charges subpool/global/cgroup counters, tries the persistent free pool under `hugetlb_lock`, optionally allocates surplus pages, commits cgroup ownership to the folio, updates the reserve map, charges memcg, and returns a locked-in hugetlb folio. Error paths carefully restore reservation state or clear restore flags to avoid inconsistent global counts.

Fault flow in `hugetlb_fault()` hashes the mapping/index to a mutex, takes the hugetlb VMA read lock to stabilize shared PMDs, allocates a huge PTE if needed, handles none/marker/migration/hwpoison PTEs, invokes userfaultfd where configured, and delegates missing-page work to `hugetlb_no_page()` or write-protect/COW work to `hugetlb_wp()`. Page table updates use huge PTE locks, MMU notifier ranges, TLB gathers, rmap updates, and reservation repair paths.

Pool resizing uses `__nr_hugepages_store_common()` and `set_max_huge_pages()`. It serializes via `h->resize_lock`, converts surplus pages first, allocates or frees pages across allowed nodes, respects reservations, supports node-specific and mempolicy-limited requests, and defers vmemmap restoration when needed. Demotion removes free source hstate folios and splits them into smaller destination hstate folios.

PMD sharing is optional. When enabled, shared hugetlb VMAs can reuse PMD page tables across compatible VMAs; unmap, mprotect, mremap, and split paths expand ranges, take the VMA/file locks, unshare PMDs, and flush table sharing before dropping the mapping lock.

## Dependencies
This file depends on core mm, hugetlbfs inode state, mempolicy/cpuset, memblock, CMA and contiguous allocation for gigantic pages, vmemmap optimization, cgroups, memcg, rmap, migration, userfaultfd, MMU notifiers, TLB gather, page isolation, memory hotplug, sysfs/sysctl/cgroup initializers, and arch hooks such as huge PTE construction and valid huge page size checks.

## Integration points
- `hugetlb_sysfs_init()`, `hugetlb_sysctl_init()`, and `hugetlb_cgroup_file_init()` expose pool controls and accounting.
- `hugetlb_cma_alloc_frozen_folio()` and `hugetlb_cma_alloc_bootmem()` supply CMA-backed gigantic folios.
- `hugetlb_vmemmap_*()` optimizes or restores struct-page backing before pool insertion or release.
- Generic VM paths call the exported hugetlb page table, fault, mremap, zap, fork, mprotect, migration, poisoning, and reservation APIs.
- hugetlbfs uses `hugetlb_reserve_pages()`, `hugetlb_unreserve_pages()`, subpools, inode reservation maps, and page-cache insertion.
- Memory hotplug and alloc-contig paths call dissolve, isolate, replace, and putback helpers to make ranges movable.

## Risks
Reservation accounting is subtle, especially the opposite semantics for private mappings and the split between global, subpool, cgroup-reserved, cgroup-usage, and memcg accounting. Many error paths must restore or deliberately consume reservations to avoid leaks or negative counters. Lock ordering is critical among `hugetlb_lock`, hstate resize locks, VMA locks, file `i_mmap` locks, page table locks, and fault mutexes. Vmemmap restoration can fail under memory pressure, causing pages to be retained as surplus or freed asynchronously. PMD sharing requires range expansion and flushing; stale shared tables can break GUP-fast or hardware walks. Gigantic page support varies by architecture and `CONFIG_CONTIG_ALLOC`, so sysfs/sysctl operations can fail for unsupported runtime allocation.

## Test/build signals
Build coverage depends on `CONFIG_HUGETLB_PAGE`, `CONFIG_ARCH_HAS_GIGANTIC_PAGE`, `CONFIG_CONTIG_ALLOC`, `CONFIG_CMA`, `CONFIG_NUMA`, `CONFIG_USERFAULTFD`, `CONFIG_HIGHMEM`, `CONFIG_HUGETLB_PMD_PAGE_TABLE_SHARING`, and `CONFIG_ARCH_WANT_GENERAL_HUGETLB`. Runtime signals include boot logs from `report_hugepages()`, sysfs/proc resizing, fault behavior on hugetlbfs mappings, cgroup limit enforcement, memory hotplug dissolve outcomes, userfaultfd missing/minor/WP tests, fork/COW behavior, mremap reservation fixups, migration/isolation tests, and demotion via sysfs.
