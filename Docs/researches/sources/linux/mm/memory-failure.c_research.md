# Research: sources/linux/mm/memory-failure.c

## Purpose

`memory-failure.c` implements Linux memory error containment for poisoned physical pages. Its hard-failure path is entered from architecture machine-check or scrubber reporting and tries to mark a page poisoned, remove or isolate it from normal use, unmap userspace mappings, deliver `SIGBUS` or `SIGKILL` where necessary, and update per-node/global poison statistics. The same file also implements software unpoisoning for injected errors and soft-offline support, where a suspicious but still-readable page is migrated or invalidated without killing processes.

## Important APIs and Data Structures

- Sysctl and sysfs state includes `memory_failure_table`, `memory_failure_attr_group`, `sysctl_memory_failure_early_kill`, `sysctl_memory_failure_recovery`, `sysctl_enable_soft_offline`, `num_poisoned_pages`, and per-node `memory_failure_stats`.
- `memory_failure(unsigned long pfn, int flags)` is the main exported hard-poison entry point for System RAM, devmap memory, architecture-managed PFNs, and non-`struct page` PFN mappings.
- `memory_failure_queue(unsigned long pfn, int flags)` is the IRQ-safe queuing entry point. It stores `struct memory_failure_entry` records in per-CPU `struct memory_failure_cpu` FIFOs and drains them from workqueue context.
- `soft_offline_page(unsigned long pfn, int flags)` tries to migrate, invalidate, or isolate a still-valid page and then mark it poisoned.
- `unpoison_memory(unsigned long pfn)` clears software-injected poison when no hardware failure has been seen and the page is not mapped, referenced, reserved, slab, page-table, offline, or otherwise unsafe.
- `hwpoison_filter_register()` and `hwpoison_filter_unregister()` install an RCU-protected test hook used to ignore selected poison events.
- `struct to_kill` records tasks, virtual addresses, and mapping-size shifts for later `SIGBUS`/`SIGKILL` delivery.
- `struct page_state` and the `error_states[]` table classify page flags into handlers such as `me_pagecache_clean()`, `me_pagecache_dirty()`, `me_swapcache_dirty()`, `me_swapcache_clean()`, `me_huge_page()`, `me_kernel()`, and `me_unknown()`.
- Hugetlb-specific tracking uses `struct raw_hwp_page`, `folio->_hugetlb_hwpoison`, `hugetlb_update_hwpoison()`, `folio_free_raw_hwp()`, `folio_clear_hugetlb_hwpoison()`, and `__get_huge_page_for_hwpoison()`.
- Non-`struct page` PFN integration is represented by the interval tree `pfn_space_itree` protected by `pfn_space_lock`, with exported `register_pfn_address_space()` and `unregister_pfn_address_space()`.

## Control Flow

Initialization runs in `memory_failure_init()`. It initializes each possible CPU's poison FIFO, spinlock, and work item, then registers `/proc/sys/vm` controls for early kill, recovery, and soft offline. `memory_failure_queue()` can later be called from interrupt context, enqueues a `(pfn, flags)` record on the current CPU, and schedules `memory_failure_work_func()`, which dispatches either `memory_failure()` or `soft_offline_page()`.

The hard-poison path starts in `memory_failure()`. It first honors `memory_failure_recovery=0` by panicking, serializes the handler with `mf_mutex`, records that a real hardware failure occurred unless the event is simulated, and resolves the PFN. If `pfn_to_online_page()` fails, it tries `arch_memory_failure()`, the non-`struct page` `memory_failure_pfn()` path, or devmap handling through `memory_failure_dev_pagemap()`. Otherwise it handles hugetlb pages through `try_memory_failure_hugetlb()` before entering the normal page path.

For normal System RAM, `memory_failure()` sets `PG_hwpoison` with `TestSetPageHWPoison()`, obtains a safe reference using `get_hwpoison_page()`, applies the optional RCU filter, and splits large non-hugetlb folios because the later handlers require a base page. If a split cannot reach order 0, it immediately collects and kills mapped processes through `kill_procs_now()` and reports `MF_MSG_UNSPLIT_THP`.

After reference acquisition and any split, the handler drains LRU additions with `shake_folio()`, locks the folio, snapshots page flags, waits for writeback when needed, and calls `hwpoison_user_mappings()`. That routine skips non-user pages, collects victim processes via anon, KSM, file, or DAX-aware reverse mapping walkers, unmaps through `unmap_poisoned_folio()`, and kills only when the page is dirty, action-required, must-kill, or failed to unmap. Finally `identify_page_state()` matches the current or saved flags against `error_states[]`, invokes the matching page action, and records the outcome with `action_result()`.

Page actions implement the containment policy. Clean page-cache pages are removed from LRU and truncated or invalidated from the mapping when possible. Dirty page-cache pages first set mapping writeback error before taking the clean path. Dirty swap-cache pages are left in swap cache as delayed poison so future faults can kill consumers, while clean swap-cache pages are removed from swap cache. Anonymous clean pages can be recovered after LRU isolation, and unknown or kernel-reserved states are ignored because safe recovery is not known.

Hugetlb handling is a separate early branch because allocation, demotion, free hugepage, and raw subpage poisoning races need the hugetlb lock-side helpers. `try_memory_failure_hugetlb()` records exact raw poisoned subpages when possible, clears migratability for poisoned in-use hugepages, handles free hugepages by dissolving and taking them off the buddy allocator, otherwise unmaps/kills users and reuses the page-state dispatcher.

Device and direct-PFN paths are force-kill oriented. `memory_failure_dev_pagemap()` lets a `dev_pagemap` provider handle the event, then falls back to `mf_generic_kill_procs()` for DAX/devmap pages. Filesystem DAX can call `mf_dax_kill_procs()` directly for a file range. Non-`struct page` PFNs are matched against registered `pfn_address_space` intervals, converted to VMA offsets, and signaled as `MF_MSG_PFN_MAP`.

Soft offline enters through `soft_offline_page()`. It validates the PFN, respects `/proc/sys/vm/enable_soft_offline`, gets a safe page reference with `MF_SOFT_OFFLINE`, applies the filter, and either calls `soft_offline_in_use_page()` or directly isolates a free/huge/freepage candidate with `page_handle_poison()`. In-use soft offline first splits THP only when it can become order 0, invalidates clean unmapped page-cache folios where possible, otherwise isolates and migrates the folio with `migrate_pages()`, then marks the original page poisoned.

## Dependencies

This file depends on core MM folio/page APIs, LRU isolation and draining, page flags, refcounting, buddy allocator isolation, memory hotplug, hugetlb, THP splitting, swap cache, page cache mappings, address-space invalidation, writeback state, memcg uncharge, migration, rmap and VMA interval trees, KSM collection, DAX locking, dev_pagemap callbacks, architecture memory-failure hooks, sysctl, sysfs attributes, tracepoints, per-CPU kfifo storage, workqueues, raw spinlocks, mutexes, RCU, and signal delivery helpers.

Conditional dependencies materially change the behavior: `CONFIG_HUGETLB_PAGE` enables raw hugepage poison tracking and hugepage-specific recovery, `CONFIG_FS_DAX` enables file-DAX victim collection and exported DAX kill support, `CONFIG_TRANSPARENT_HUGEPAGE` enables PMD poisoning checks and split handling, and `CONFIG_KSM` enables KSM deduplicated-page victim de-duplication.

## Integration Points

Architecture machine-check code and hardware error handlers integrate through `memory_failure()` or the IRQ-safe `memory_failure_queue()`. Page-fault, swap, and poisoned-entry code relies on `PG_hwpoison`, softleaf hwpoison entries, and delayed swap-cache poison to turn future access into `SIGBUS`. Filesystems integrate through mapping operations such as `error_remove_folio`, mapping error reporting, DAX entry locks, and `mf_dax_kill_procs()`. Device memory providers integrate through `dev_pagemap->ops->memory_failure()` and `register_pfn_address_space()`.

Userspace-visible integration includes `/proc/sys/vm/memory_failure_early_kill`, `/proc/sys/vm/memory_failure_recovery`, `/proc/sys/vm/enable_soft_offline`, per-NUMA-node `memory_failure` statistics, and signal payloads carrying poisoned virtual addresses and mapping-size information. Test and injection tooling integrates through the hwpoison filter hook, `unpoison_memory()`, and the `MF_SW_SIMULATED` flag.

## Risks

The primary risks are races with normal page lifecycle transitions. The handler may run while pages are being allocated, freed, split, migrated, reclaimed, written back, mapped, unmapped, or dissolved from hugetlb pools, so small ordering changes around `PG_hwpoison`, page references, folio locks, `zone_pcp_disable()`, and `mf_mutex` can convert a recoverable race into a leak, use-after-free, double unpoison, or missed isolation.

Victim collection is intentionally expensive and depends on rmap structures that are destroyed by unmapping, so collection must precede `try_to_unmap()`. If address discovery fails, the code may escalate to `SIGKILL`; if unmapping fails, leaving a poisoned page mapped can trigger repeated action-required machine checks. DAX and direct-PFN memory have no replacement page to fault in, so their paths must consistently use must-kill semantics.

The page-state table is conservative but fragile. It relies on current and saved flags, and the handlers assume the page is locked and will be unlocked by the selected action. Adding a new recoverable state without a testable containment path risks silently corrupting file data, losing dirty state, or freeing memory that still has extra pins.

Hugetlb raw poison tracking can become unreliable if metadata allocation fails or vmemmap-optimized tail pages cannot be represented, which intentionally prevents some unpoison/free flows. `unpoison_memory()` is disabled after real hardware poison because clearing software state cannot repair hardware corruption.

## Test and Build Signals

Build coverage should include configurations with and without `CONFIG_HUGETLB_PAGE`, `CONFIG_FS_DAX`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_KSM`, devmap support, memory hotplug, swap, memcg, and NUMA, because large sections are conditional and interact with different MM subsystems. Compile-time signals include exported symbol availability for `memory_failure`, `memory_failure_queue`, `unpoison_memory`, filter registration, DAX kill support, and PFN address-space registration.

Runtime signals include correct sysctl registration, per-node statistics increments, trace `memory_failure_event` emission, no lockdep warnings around `mf_mutex`, folio locks, i_mmap locks, hugetlb locks, DAX locks, and RCU sections, and no leaked poison counts after simulated unpoison. Functional tests should cover free buddy pages, clean and dirty page-cache pages, anonymous mapped pages, swap-cache pages, mlocked/unevictable pages, THP split success and failure, hugetlb free and in-use cases, DAX/devmap fallbacks, non-`struct page` PFN mappings, queue overflow behavior, disabled recovery panic policy, disabled soft offline policy, and the already-poisoned action-required path.
