# Research: sources/linux/mm/huge_memory.c

## Purpose

`huge_memory.c` implements Linux transparent huge page (THP) support for PMD-sized and selected multi-size THP mappings. It owns global THP policy flags, huge zero folio lifetime management, sysfs controls and statistics, anonymous huge PMD fault handling, huge PMD/PUD insertion helpers, copy/zap/move/protection updates for huge page-table entries, folio splitting, deferred split shrinkers, debugfs-triggered splits, and THP migration entry conversion.

## Important APIs/Data Structures

- Global THP policy state is held in `transparent_hugepage_flags`, `huge_anon_orders_always`, `huge_anon_orders_madvise`, and `huge_anon_orders_inherit`.
- The huge zero page path uses `huge_zero_folio`, `huge_zero_pfn`, `huge_zero_refcount`, `mm_get_huge_zero_folio()`, `mm_put_huge_zero_folio()`, and the `thp-zero` shrinker.
- `__thp_vma_allowable_orders()` is the central eligibility helper for anonymous, shmem, file, DAX, special, page-fault, smaps, and forced-collapse users.
- Sysfs policy and stats are exposed under `transparent_hugepage` through attributes such as `enabled`, `defrag`, `use_zero_page`, `hpage_pmd_size`, `shrink_underused`, per-size `enabled`, and per-size `stats/*`.
- Per-size THP sysfs objects are represented by `struct thpsize` and tracked on `thpsize_list`; per-CPU multi-size counters live in `DEFINE_PER_CPU(struct mthp_stat, mthp_stats)`.
- Fault and insertion APIs include `do_huge_pmd_anonymous_page()`, `do_huge_pmd_wp_page()`, `do_huge_pmd_numa_page()`, `do_huge_pmd_device_private()`, `vmf_insert_pfn_pmd()`, `vmf_insert_folio_pmd()`, and optional PUD equivalents.
- Page-table manipulation helpers include `touch_pmd()`, `huge_pmd_set_accessed()`, `copy_huge_pmd()`, `zap_huge_pmd()`, `move_huge_pmd()`, `change_huge_pmd()`, `__pmd_trans_huge_lock()`, and optional PUD variants.
- Splitting APIs include `split_huge_pmd_locked()`, `__split_huge_pmd()`, `split_huge_pmd_address()`, `folio_check_splittable()`, `folio_split_unmapped()`, `__split_huge_page_to_list_to_order()`, `folio_split()`, `min_order_for_split()`, and `split_folio_to_list()`.
- Deferred split state is held in per-node or per-memcg `struct deferred_split` queues, with `deferred_split_folio()`, `__folio_unqueue_deferred_split()`, `deferred_split_count()`, and `deferred_split_scan()` attached to the `thp-deferred_split` shrinker.
- Debug and migration hooks include the `split_huge_pages` debugfs file, `set_pmd_migration_entry()`, and `remove_migration_pmd()`.

## Control Flow

Boot setup starts in `hugepage_init()`. It first rejects unsupported hardware by setting `TRANSPARENT_HUGEPAGE_UNSUPPORTED`, verifies `HPAGE_PMD_ORDER`, creates sysfs state through `hugepage_init_sysfs()`, initializes khugepaged, registers THP shrinkers, disables THP by default on systems below 512 MiB of RAM, and finally starts or stops khugepaged according to policy. Boot parameters `transparent_hugepage=` and `thp_anon=` parse global and anonymous per-order policy before or during initialization.

Eligibility decisions flow through `__thp_vma_allowable_orders()`. The function intersects requested orders with supported anonymous, file, DAX, or special-DAX orders; rejects disabled hardware, disabled VMAs, VDSO mappings, incompatible khugepaged paths, unsuitable alignment or size, temporary stacks, and uninitialized anonymous VMAs outside smaps/page-fault contexts. Shmem uses its own mount/sysfs policy, while regular file THP requires global policy or `VM_HUGEPAGE` unless forced collapse applies.

Anonymous PMD faults enter `do_huge_pmd_anonymous_page()`. The fault checks PMD-order suitability, prepares anonymous VMA state, lets khugepaged track the VMA, and maps the huge zero folio for read faults when allowed. Otherwise it allocates and charges a PMD-order folio in `vma_alloc_anon_folio_pmd()`, allocates a deposited PTE page table, handles userfaultfd missing faults, deposits the page table, installs the PMD with `map_anon_folio_pmd_pf()`, updates counters, and queues the folio for deferred splitting.

Write-protect faults use `do_huge_pmd_wp_page()`. Huge zero PMDs are replaced by a newly allocated anonymous THP when possible, with MMU notifier invalidation around the replacement. Non-zero THPs attempt reuse when `PageAnonExclusive` or refcount conditions allow; otherwise the PMD is split and the caller falls back to small-page handling. NUMA hinting faults in `do_huge_pmd_numa_page()` restore protections or migrate misplaced folios after checking writable-upgrade constraints.

Copy, zap, move, and protection operations all take page-table locks before trusting huge entries. `copy_huge_pmd()` copies anonymous huge PMDs during fork, handles huge zero PMDs, non-present migration/device-private entries, write-protects COW mappings, and splits pinned THPs when duplicate anonymous rmap fails. `zap_huge_pmd()` clears a huge PMD, removes rmap and counters, withdraws deposited page tables when required, and hands the folio to TLB gather. `move_huge_pmd()` relocates a huge PMD during remap, moving deposited page tables and preserving soft-dirty and userfaultfd-wp state. `change_huge_pmd()` updates protections, NUMA protnone state, soft-dirty, and userfaultfd-wp bits without transiently clearing the PMD in races where zapping also runs under the read mmap lock.

PMD splitting is implemented by `__split_huge_pmd_locked()`. File and special mappings are usually zapped or unmapped as huge entries. Anonymous huge zero PMDs are expanded into special zero PTEs. Present anonymous THPs, migration entries, and device-private entries are converted into PTEs while preserving dirty, young, soft-dirty, userfaultfd-wp, migration, device-private, and anonymous-exclusive state. The code withdraws the deposited page table only after invalidating the PMD, fills PTEs, uses a write barrier, and then repopulates the PMD with the PTE page table.

Folio splitting is handled separately from PMD splitting. `__folio_split()` validates the target order, locks anon-vma or mapping state, releases filesystem private state when needed, unmaps the folio, freezes expected references, updates xarray/page-cache or swap-cache state, copies metadata into new folios via `__split_folio_to_order()`, updates memory cgroup/page-owner/allocation-tag state, remaps anonymous migration entries when appropriate, and unlocks or frees resulting folios. `folio_split()` supports non-uniform splits around a chosen subpage, while `split_huge_page_to_list_to_order()` performs uniform splits.

Deferred splitting is queued by `deferred_split_folio()` for partially mapped or underused large folios. The shrinker drains per-node or per-memcg queues in batches, pins folios while removing queue entries, splits partially mapped folios when it can lock them, optionally detects underused THPs by comparing subpages against the zero page, and requeues folios that still need attention. Memcg teardown rehomes queued folios through `reparent_deferred_split_queue()`.

Debugfs support creates `split_huge_pages`. Writes can split all LRU THPs, split THPs in a PID virtual-address range, or split file-backed THPs in an offset range. Migration support replaces huge PMDs with migration entries in `set_pmd_migration_entry()` and restores huge PMDs or device-private entries in `remove_migration_pmd()`, preserving dirty, young, soft-dirty, userfaultfd-wp, and anonymous-exclusive state.

## Dependencies

This file depends on the MM core: VMAs, `mm_struct`, page tables, folios, rmap, LRU, swap cache, xarray page cache, memcg charging, memory reclaim shrinkers, khugepaged, shmem, DAX, hugetlb checks, userfaultfd, NUMA balancing, page migration, device-private memory, MMU notifiers, TLB gather, debugfs, sysfs, tracepoints, page owner, pgalloc tags, and architecture PMD/PUD THP helpers. Local headers `internal.h` and `swap.h` provide MM-internal helpers. Major configuration gates include `CONFIG_SYSFS`, `CONFIG_SHMEM`, `CONFIG_MEMCG`, `CONFIG_DEBUG_FS`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, `CONFIG_USERFAULTFD`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`, `CONFIG_READ_ONLY_THP_FOR_FS`, `CONFIG_PERSISTENT_HUGE_ZERO_FOLIO`, and architecture page-table deposit requirements.

## Integration Points

The file provides THP behavior for anonymous page faults, fork, mremap, madvise, mprotect, NUMA balancing, userfaultfd move, reclaim, memory compaction, page migration, and khugepaged collapse decisions. Filesystems and DAX drivers integrate through `->huge_fault()`, file THP eligibility, and `vmf_insert_pfn_pmd()` or `vmf_insert_folio_pmd()`. Sysfs users control THP policy and observe per-size stats under `/sys/kernel/mm/transparent_hugepage`. The shrinker integrates with global and memcg reclaim to split deferred THPs. Debugfs provides an operator/developer split trigger. Tracepoints and VM counters expose allocation, fallback, split, zero-page, and migration events to diagnostics and tests.

## Risks

The highest risk is page-table concurrency. PMD/PUD entries must be rechecked under the right lock, deposited page tables must be withdrawn only at architecture-safe points, and transient invalid states must not race with zapping, faults, GUP-fast, or secondary MMUs. Missing a TLB flush or MMU notifier can leave stale huge translations active.

Rmap and refcount accounting are fragile. THP split paths depend on exact expected references, anonymous-exclusive propagation, memcg state, swapcache/pagecache references, and deferred-list removal. Unexpected pins or stale page-cache xarray entries can cause split failure, data loss, or use-after-free bugs.

Policy state is global and partly per-order. Changes to `transparent_hugepage_flags`, anonymous order bitmaps, shmem policy, or defrag modes can affect khugepaged, page-fault allocation latency, reclaim behavior, and memory footprint. Boot parameter parsing must keep the always/madvise/inherit bitmaps mutually exclusive.

Special mappings are easy to mishandle. DAX, PFNMAP, MIXEDMAP, device-private memory, migration entries, huge zero PMDs, shmem, read-only file THP, and PUD-sized mappings all have different rmap, counter, deposit, and split rules.

Debugfs split commands intentionally walk broad process or file ranges. They must tolerate races with VMA changes, truncation, mapping replacement, folio order changes, and filesystem minimum order constraints without corrupting mappings.

## Test/Build Signals

Build coverage should include THP with and without `CONFIG_SYSFS`, `CONFIG_SHMEM`, `CONFIG_MEMCG`, `CONFIG_DEBUG_FS`, `CONFIG_USERFAULTFD`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, `CONFIG_READ_ONLY_THP_FOR_FS`, and `CONFIG_PERSISTENT_HUGE_ZERO_FOLIO`. Architectures with and without page-table deposit requirements need coverage because the PMD split/zap paths differ.

Runtime signals include clean boot creation of `/sys/kernel/mm/transparent_hugepage`, valid per-size `hugepages-*kB` directories, khugepaged start/stop behavior after `enabled` changes, successful huge zero folio allocation and reclaim, THP allocation/fallback counters changing under anonymous faults, and stable `split`, `split_failed`, and `split_deferred` stats.

Functional tests should exercise anonymous read and write faults, huge zero write-protect faults, fork/COW of THPs, `madvise(MADV_FREE)` over full and partial PMD ranges, `mprotect()` and NUMA balancing over huge PMDs, `mremap()` of huge PMDs, userfaultfd movement, reclaim-driven deferred splits, explicit debugfs splits by PID and file, shmem/file-backed THP splits, and migration to/from PMD migration or device-private entries. Useful failure signals are lockdep splats, VM_BUG_ON/VM_WARN_ON hits, refcount leaks, memcg accounting drift, stale TLB symptoms, split queue corruption, unexpected `-EAGAIN` loops, or mismatch between VM counters and observed mappings.
