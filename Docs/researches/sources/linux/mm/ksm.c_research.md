# Research: sources/linux/mm/ksm.c

## Purpose

`ksm.c` implements Kernel Samepage Merging for anonymous memory. It lets userspace mark VMAs as mergeable, then a background kernel thread (`ksmd`) scans those VMAs, finds pages with identical content, write-protects them, and maps them to a shared KSM page. The file also exposes KSM tuning and statistics through sysfs, supports process-wide "merge any" mode, and integrates KSM pages with reverse mapping, migration, memory failure handling, swap-in copy decisions, NUMA memory hotplug, and `/proc` accounting.

The main algorithm is deliberately conservative: a page must remain content-stable across scans before it is placed in the unstable tree, then it can be merged into the stable tree only after an exact content comparison and page-table write protection.

## Important APIs And Data Structures

- `struct ksm_mm_slot` wraps the generic `struct mm_slot` and owns the per-mm singly linked `rmap_list`.
- `struct ksm_scan` is the global scan cursor: current mm slot, address, rmap-list pointer, and completed full-scan sequence number.
- `struct ksm_rmap_item` tracks one mergeable virtual address. Its `address` stores low-bit state flags (`UNSTABLE_FLAG`, `STABLE_FLAG`, sequence bits), and its unions represent unstable-tree membership or stable-tree reverse-map linkage.
- `struct ksm_stable_node` represents stable-tree entries, duplicate entries, migration-list entries, and chain heads. Regular nodes point to a KSM page frame through `kpfn`; chain nodes group multiple KSM pages with identical content when `ksm_max_page_sharing` forces multiple copies.
- `root_stable_tree` and `root_unstable_tree` are red-black tree root arrays. With `merge_across_nodes`, index 0 covers all NUMA nodes; otherwise each node has its own trees.
- `migrate_nodes` temporarily holds stable nodes whose KSM page migrated away from the tree's NUMA node.
- Public KSM entry points include `ksm_madvise()`, `ksm_enable_merge_any()`, `ksm_disable_merge_any()`, `ksm_disable()`, `__ksm_enter()`, `__ksm_exit()`, `ksm_vma_flags()`, `ksm_might_need_to_copy()`, `rmap_walk_ksm()`, `collect_procs_ksm()`, and `folio_migrate_ksm()`.

## Control Flow

Initialization runs through `ksm_init()`: it computes the zero-page checksum, creates slab caches, starts the `ksmd` kthread, registers the `/sys/kernel/mm/ksm` attribute group when sysfs is enabled, and registers the memory-hotplug notifier when configured.

Users opt memory into KSM through `madvise(..., MADV_MERGEABLE)`, which reaches `ksm_madvise()` via `madvise.c`. If the mm is not already tracked, `__ksm_enter()` allocates and inserts a `ksm_mm_slot`, marks `MMF_VM_MERGEABLE`, grabs an mm reference, and wakes `ksmd` if needed. `MADV_UNMERGEABLE`, `ksm_disable()`, and `ksm_disable_merge_any()` call `break_ksm()` on affected ranges before clearing mergeability.

`ksm_scan_thread()` loops while KSM is enabled. Under `ksm_thread_mutex`, it waits for memory offlining to clear, scans up to `ksm_thread_pages_to_scan` pages via `ksm_do_scan()`, then sleeps on `ksm_iter_wait` or `ksm_thread_wait`. `scan_get_next_rmap_item()` walks mergeable VMAs, finds anonymous pages through a page-table walker, creates or reuses `ksm_rmap_item`s, prunes stale trailing rmap items, resets unstable trees at full-scan boundaries, and increments `ksm_scan.seqnr`.

`cmp_and_merge_page()` is the core merge path. Non-KSM pages first have their checksum compared to the previous scan; changed pages are skipped. Zero-page merging is attempted if enabled. Otherwise the page is searched in the stable tree; on a match, `try_to_merge_with_ksm_page()` write-protects and replaces the PTE, then `stable_tree_append()` records the reverse mapping. If no stable match exists, `unstable_tree_search_insert()` either inserts the page or finds an identical unstable candidate. Two matching unstable pages are converted to a new KSM page by `try_to_merge_two_pages()`, inserted with `stable_tree_insert()`, and both rmap items are appended.

Unmerging uses `break_ksm()`, which page-walks for KSM PTEs and repeatedly invokes `handle_mm_fault(..., FAULT_FLAG_UNSHARE | FAULT_FLAG_REMOTE)` until the range no longer maps KSM pages or an unrecoverable fault occurs. Stable-node cleanup uses `ksm_get_folio()` as a keyhole reference check: the stable node does not pin the KSM folio, so stale nodes are detected from `folio->mapping` and pruned lazily.

## Dependencies

This file depends on core MM primitives: VMAs, page-table walking, reverse mapping, anon_vma locking, folios, swap, memcg charging, mmu notifiers, TLB/cache flushing, slab caches, red-black trees, hlist/list utilities, xxhash, scheduler wait queues, kthreads, freezer integration, and memory hotplug notifiers. It includes local MM helpers from `internal.h` and `mm_slot.h`, and emits KSM tracepoints from `trace/events/ksm.h`.

Configuration gates change the surface area: `CONFIG_SYSFS` controls runtime knobs, `CONFIG_NUMA` splits trees per node, `CONFIG_SWAP` exposes rmap and swap-in-copy behavior, `CONFIG_MEMORY_FAILURE` enables victim collection, `CONFIG_MIGRATION` updates stable nodes on folio migration, `CONFIG_MEMORY_HOTREMOVE` blocks scans during offlining, and `CONFIG_PROC_FS` exposes process-level KSM profit/mergeability helpers.

## Integration Points

- `madvise.c` calls `ksm_madvise()` for `MADV_MERGEABLE` and `MADV_UNMERGEABLE`.
- VMA creation paths can call `ksm_vma_flags()` to apply process-wide `MMF_VM_MERGE_ANY` policy to compatible new VMAs.
- mm lifecycle code calls `__ksm_enter()` and `__ksm_exit()` to manage KSM mm slots and lifetime references.
- Reverse-map walkers call `rmap_walk_ksm()` for KSM folios, including migration and reclaim users.
- Swap fault handling calls `ksm_might_need_to_copy()` when a KSM or anon folio might need a private copy.
- Memory-failure code can call `collect_procs_ksm()` to find affected tasks mapping a poisoned KSM page.
- Migration calls `folio_migrate_ksm()` to retarget stable nodes to the new PFN.
- Sysfs attributes under `mm_kobj/ksm` provide runtime controls such as `run`, `pages_to_scan`, `sleep_millisecs`, `merge_across_nodes`, `max_page_sharing`, `use_zero_pages`, `smart_scan`, and advisor settings.

## Risks

- Stable nodes deliberately avoid pinning KSM folios. Correctness depends on `folio->mapping` keyhole checks, memory barriers around migration, and lazy stale-node pruning.
- Tree nodes have multiple overlaid roles. The chain/dup/list/rbtree encoding is compact but fragile; incorrect role transitions can corrupt rbtrees or hlist state.
- Merge operations require precise ordering of PTE clearing, TLB flushing, mmu notifier ranges, anon exclusive handling, and mapcount/refcount checks to avoid races with GUP, direct I/O, migration, and COW.
- `break_ksm()` may fail with OOM while undoing KSM; the code intentionally leaves retryable work for later scans, so callers must preserve mergeable state until unsharing succeeds.
- NUMA policy changes and memory hotremove can make stable nodes point to pages in the wrong tree or to offlined PFNs; the migration list and hotplug notifier are critical.
- Smart-scan skipping improves CPU use but risks slower convergence for pages that eventually become mergeable.

## Test And Build Signals

- Build coverage depends heavily on configuration combinations: `CONFIG_KSM`, `CONFIG_SYSFS`, `CONFIG_NUMA`, `CONFIG_SWAP`, `CONFIG_MIGRATION`, `CONFIG_MEMORY_FAILURE`, `CONFIG_MEMORY_HOTREMOVE`, and `CONFIG_PROC_FS`.
- Useful runtime signals are sysfs counters: `pages_scanned`, `pages_shared`, `pages_sharing`, `pages_unshared`, `pages_volatile`, `pages_skipped`, `full_scans`, `stable_node_chains`, `stable_node_dups`, `ksm_zero_pages`, and `general_profit`.
- Functional testing should cover `MADV_MERGEABLE`/`MADV_UNMERGEABLE`, `run=1` scanning, `run=2` full unmerge, zero-page mode, process-wide merge-any mode, max sharing limits, forked KSM pages, THP split paths, swap-in of KSM pages, and NUMA merge-across-nodes transitions.
- Race-sensitive validation should include migration, memory hotremove, mm exit while scanning, userfaultfd interactions through madvise unmap paths, GUP/direct-I/O interference, and concurrent writes that break COW.
