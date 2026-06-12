# Research: sources/linux/mm/memory.c

## Purpose

`sources/linux/mm/memory.c` is a central MMU-backed virtual memory implementation file. It owns the ordinary page-table lifecycle and most non-architecture-specific page fault handling for Linux memory mappings: allocating and freeing page-table levels, copying mappings during fork, zapping/unmapping PTEs, inserting driver/kernel pages and PFNs into VMAs, remapping physical memory, resolving anonymous/file/swap/COW faults, and providing helpers for remote process memory access.

The file is not a single narrow subsystem. It is the glue layer between VMA policy, architecture page-table primitives, reverse mapping, swap, transparent huge pages, userfaultfd, memory cgroups, MMU notifiers, NUMA balancing, and driver mmap APIs.

## Important APIs And Data Structures

Major exported or externally visible APIs include:

- `free_pgd_range()` and `free_pgtables()` tear down page-table ranges after unmapping.
- `pmd_install()`, `__pte_alloc()`, `__pte_alloc_kernel()`, `__p4d_alloc()`, `__pud_alloc()`, and `__pmd_alloc()` allocate and publish page-table levels with required ordering.
- `vm_normal_page()`, `vm_normal_folio()`, and huge-leaf variants classify present mappings as normal refcounted memory or special PFN/zero-page mappings.
- `copy_page_range()` copies page tables during fork, including COW write-protection, swap entries, migration entries, device-private/exclusive entries, PTE markers, large folio batches, and MMU notifier invalidation.
- `unmap_vmas()`, `zap_vma_range_batched()`, `zap_vma_range()`, `zap_special_vma_range()`, `zap_vma_for_reaping()`, `unmap_mapping_folio()`, `unmap_mapping_pages()`, and `unmap_mapping_range()` remove mappings while updating rmap, RSS, swap, userfaultfd markers, and TLB gather state.
- `vm_insert_page()`, `vm_insert_pages()`, `vm_map_pages()`, `vm_map_pages_zero()`, `vmf_insert_pfn()`, `vmf_insert_pfn_prot()`, `vmf_insert_page_mkwrite()`, `vmf_insert_mixed()`, and `vmf_insert_mixed_mkwrite()` are driver-facing insertion paths.
- `remap_pfn_range()`, `remap_pfn_range_prepare()`, `remap_pfn_range_complete()`, `simple_ioremap_prepare()`, and `vm_iomap_memory()` map physical/PFN ranges into userspace VMAs.
- `apply_to_page_range()` and `apply_to_existing_page_range()` walk page tables and invoke a caller callback over PTEs.
- `finish_fault()`, `do_set_pmd()`, `set_pte_range()`, `do_swap_page()`, `map_anon_folio_pte_nopf()`, `handle_mm_fault()`, and internal helpers implement normal fault resolution.
- `follow_pfnmap_start()` and `follow_pfnmap_end()` safely inspect PFNMAP/IO mappings while holding the relevant page-table lock.
- `access_remote_vm()`, `access_process_vm()`, and, under `CONFIG_BPF_SYSCALL`, `copy_remote_vm_str()` access another task's address space through GUP-like helpers.
- `folio_zero_user()`, `copy_user_large_folio()`, and `copy_folio_from_user()` provide large-folio user-memory initialization/copy helpers under huge-page-related configs.

Core data structures and concepts:

- `struct vm_area_struct` carries VMA flags, operations, file mapping, protections, and VMA range.
- `struct mm_struct` owns page-table roots, RSS counters, mmap lock state, write-protect seqcount, and memcg fault context.
- `struct vm_fault` is the per-fault state object threaded through missing, swap, write-protect, NUMA, THP, and file fault paths.
- `pgd_t`, `p4d_t`, `pud_t`, `pmd_t`, and `pte_t` represent the page-table hierarchy.
- `struct mmu_gather` batches TLB invalidation and deferred freeing during unmap/zap.
- `struct zap_details` tunes unmap behavior such as skipping COW pages, dropping markers, reaping, and reclaiming empty PTE tables.
- `struct folio` is the primary physical memory object for page-cache, anonymous, swapcache, and large-folio paths.
- `softleaf_t`, swap entries, migration entries, device-private/exclusive entries, PTE markers, and userfaultfd write-protect markers encode non-present PTE states.
- `struct mmu_notifier_range` synchronizes CPU page-table changes with secondary MMUs/devices.

## Control Flow

Page-table teardown starts at `free_pgtables()` or `free_pgd_range()`, walks from PGD down to PTE pages, clears parent entries, frees child tables through TLB-gather helpers, and updates per-mm page-table counters. The logic uses floor/ceiling range checks to avoid freeing page-table pages still shared with neighboring VMAs.

Fork copying starts in `copy_page_range()`. It skips VMAs that can be lazily faulted, delegates hugetlb VMAs to hugetlb code, starts an MMU notifier invalidation for COW mappings, then descends through PGD/P4D/PUD/PMD/PTE levels. At PTE level it batches adjacent entries where possible, write-protects COW mappings in both parent and child, duplicates rmap/refcounts for normal folios, handles swap/migration/device entries, preserves or clears userfaultfd write-protect state as appropriate, and preallocates copy pages outside page-table locks when pinned anonymous pages require immediate copy.

Unmapping starts through `unmap_vmas()` or `zap_vma_range_batched()`, wraps the range in MMU notifier invalidations, and calls `__zap_vma_range()`. Ordinary mappings descend to `zap_pte_range()`, where the file clears present and non-present PTEs, updates RSS counters, removes rmap entries, marks dirty/accessed file folios, frees swap entries, installs retained userfaultfd markers when required, and uses `mmu_gather` to batch TLB and page freeing. Huge PMD/PUD entries are zapped directly when possible or split before falling back to PTE zapping.

Driver page/PFN insertion flows allocate or locate the target PTE through `walk_to_pmd()` and `get_locked_pte()`, validate page/PFN suitability, then install either normal refcounted PTEs or special PFN PTEs. `VM_MIXEDMAP`, `VM_PFNMAP`, COW restrictions, zero-page rules, and cachemode/protection checks are enforced before installation.

Physical remap flows prepare VMA metadata and `vm_pgoff`, mark remap flags, then recursively allocate page-table levels and install special PFN PTEs. If a partial remap fails, the file proactively zaps the attempted range to avoid dangling unrefcounted mappings.

Fault handling enters at `handle_mm_fault()`. It sanitizes fault flags, checks architecture access permission, enters memcg user-fault accounting when needed, dispatches hugetlb VMAs to hugetlb code, and otherwise calls `__handle_mm_fault()`. The internal handler allocates upper page-table levels, attempts transparent huge PUD/PMD handling, handles huge write-protect and NUMA faults, and falls back to `handle_pte_fault()`.

`handle_pte_fault()` classifies the PTE state:

- missing PTEs go to `do_pte_missing()`, which dispatches anonymous faults to `do_anonymous_page()` and file/special faults to `do_fault()`;
- non-present PTEs go to `do_swap_page()`, which also handles migration, device, hwpoison, guard, and userfaultfd marker states;
- present `pte_protnone()` entries on accessible VMAs go to `do_numa_page()`;
- write or unshare faults on read-only PTEs go to `do_wp_page()`;
- ordinary access faults mark the PTE young/dirty and update architecture MMU cache state.

Anonymous faults either map the shared zero page for read faults or allocate/charge a new anonymous folio, possibly a large folio when transparent huge-page policy and empty PTE ranges allow it. File faults call VMA `fault`, `map_pages`, `page_mkwrite`, or `huge_fault` operations as appropriate, then `finish_fault()` installs the final PTE/PMD and rmap/RSS state. Swap faults locate or read the swapcache folio, validate the PTE under the page-table lock, restore architecture swap metadata, update RSS and swap counters, rebuild anon rmap, possibly map large swapped folios, and then optionally perform write-protect handling for write faults.

## Dependencies

This file depends heavily on generic MM headers for VMAs, folios, page tables, swap, highmem, page cache, rmap, memcg, migration, mmap locking, userfaultfd, KSM, NUMA, DAX, OOM, debugfs, pgalloc, and user access. Architecture dependencies enter through `asm/io.h`, `asm/mmu_context.h`, `asm/tlb.h`, and `asm/tlbflush.h`, plus architecture hooks such as `update_mmu_cache*()`, `flush_tlb_*()`, `pfn_modify_allowed()`, `arch_vma_access_permitted()`, `arch_swap_restore()`, `arch_do_swap_page_nr()`, and `arch_wants_old_prefaulted_pte()`.

Internal MM dependencies include `"pgalloc-track.h"`, `"internal.h"`, and `"swap.h"`. The file expects many helpers supplied by neighboring MM code: hugetlb fault/unmap/copy helpers, transparent huge-page split and fault helpers, migration wait/migrate helpers, rmap add/remove helpers, memcg charging/accounting, swap cache/readahead/freeing, KSM copy checks, VMA maple-tree iteration, and MMU notifier APIs.

Several code paths are conditionally compiled or behavior-gated by configuration symbols, including `CONFIG_COMPAT_BRK`, `CONFIG_FIND_NORMAL_PAGE`, `CONFIG_PGTABLE_HAS_HUGE_LEAVES`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, `CONFIG_DEBUG_FS`, `CONFIG_NUMA_BALANCING`, `CONFIG_PER_VMA_LOCK`, `CONFIG_LRU_GEN`, `CONFIG_HAVE_IOREMAP_PROT`, `CONFIG_BPF_SYSCALL`, `CONFIG_HUGETLBFS`, and split PTE lock options.

## Integration Points

Architecture page fault handlers call `handle_mm_fault()` after locating a VMA and determining fault flags. The return value uses `VM_FAULT_*` bits that architecture fault code interprets for retry, signal, OOM, major/minor accounting, and completed faults.

Process creation integrates through `copy_page_range()`, which is part of duplicating an address space and is tightly coupled to COW, write-protect sequencing, MMU notifiers, and rmap.

VMA teardown and invalidation integrate through `unmap_vmas()`, `zap_vma_range*()`, and `free_pgtables()`. File truncation and page-cache invalidation reach this file through `unmap_mapping_folio()`, `unmap_mapping_pages()`, and `unmap_mapping_range()`.

Driver mmap and fault handlers integrate through page/PFN insertion APIs and remap APIs. These paths are the sanctioned way for drivers to expose kernel pages, IO memory, DAX-like PFNs, and mixed mappings to userspace.

Userfaultfd integrates across missing faults, write-protect faults, PTE markers, zap behavior, fork copying, and large-folio fallback decisions. The file often falls back to per-page operations when userfaultfd requires precise fault delivery.

Secondary MMUs and device memory integrate through MMU notifier ranges, device-private/exclusive entries, `migrate_to_ram`, and PFNMAP tracking. Ordering of invalidation relative to PTE changes is security- and correctness-critical.

Remote memory access integrates through `access_process_vm()` and `access_remote_vm()`, which use VMA lookup, stack expansion, GUP-style page access, and VMA `access` callbacks for IO/PFN mappings.

## Risks

Concurrency is the dominant risk. Many paths intentionally drop and reacquire page-table locks, folio locks, mmap locks, or VMA locks, then revalidate entries with `pte_same()`/`pmd` checks. Missing any revalidation can produce stale mappings, lost faults, use-after-free, or incorrect dirty/accessed state.

TLB and MMU notifier ordering is fragile. COW updates, zap paths, device-exclusive restoration, and PFN remaps require specific ordering between clearing PTEs, flushing TLBs, updating rmap/mapcounts, and notifying secondary MMUs.

Special mapping classification is subtle. `vm_normal_page()` behavior differs across architectures with or without `pte_special()`, and VM_PFNMAP/VM_MIXEDMAP/COW/zero-page rules directly affect refcounting. Misclassification can leak references, over-refcount IO memory, or permit invalid GUP pins.

Large folio and THP support creates fallback complexity. Fault-around, file THP PMDs, anonymous large folios, large swapin, and userfaultfd per-page semantics all interact with VMA bounds, PTE table boundaries, i_size SIGBUS semantics, and poisoned subpages.

Swap and migration entry handling must preserve exclusivity, soft-dirty, uffd-wp, memcg charges, swap counts, and stable-write constraints. Incorrect handling can break COW isolation or corrupt swap-backed anonymous memory.

OOM reaping and nonblocking paths must avoid sleeping in paths that are explicitly designed for reclaim or kill progress. `zap_vma_for_reaping()` and related zap logic carry special restrictions.

Remote access paths must avoid direct page-table walks for ordinary memory and must handle stack expansion, IO mappings, and partial copies correctly. Using PFN information after `follow_pfnmap_end()` without external synchronization is explicitly documented as unsafe.

## Test And Build Signals

The file exposes many symbols used by the rest of the kernel through `EXPORT_SYMBOL()` and `EXPORT_SYMBOL_GPL()`, so compile/link failures are likely if signatures drift. Important exported symbols include `handle_mm_fault`, `remap_pfn_range`, `vm_insert_page`, `vm_insert_pages`, `vm_map_pages`, `vmf_insert_pfn`, `vmf_insert_mixed`, `zap_special_vma_range`, `unmap_mapping_pages`, `unmap_mapping_range`, `follow_pfnmap_start`, `follow_pfnmap_end`, and `access_process_vm`.

Initialization signals include `subsys_initcall(init_mm_sysctl)` for the `kernel.randomize_va_space` sysctl, `__setup("norandmaps", disable_randmaps)` for boot-time ASLR disabling, and `late_initcall(fault_around_debugfs)` under `CONFIG_DEBUG_FS` for `/sys/kernel/debug/fault_around_bytes`-style fault-around tuning.

Runtime self-check signals are extensive: `VM_WARN_ON_ONCE`, `VM_BUG_ON`, `BUG_ON`, `WARN_ON_ONCE`, bad page-map reporting, page-table dump diagnostics, RSS/mapcount sanity checks, hwpoison handling, and tainting on corrupted page maps. These are important because many regressions would manifest as warnings rather than simple functional failures.

Behavioral test coverage should exercise fork/COW, anonymous read/write faults, file read/write faults, shared writable mappings with `page_mkwrite`, swapin including exclusive swap entries, userfaultfd missing/write-protect markers, truncation invalidation, driver-style `vm_insert_*` and `remap_pfn_range` users, THP/large-folio fallbacks, NUMA balancing faults, OOM reaping, and remote memory access. Configuration matrix coverage matters because large sections are gated by THP, hugetlb, debugfs, BPF syscall support, ioremap access, per-VMA locking, LRU generation, split PTE locks, and architecture page-table capabilities.
