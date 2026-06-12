# Research: sources/linux/mm/page_alloc.c

## Purpose

`page_alloc.c` is the kernel's zoned buddy page allocator implementation. It owns the core paths for allocating and freeing physical pages, managing per-zone buddy freelists, per-CPU page caches, watermarks, NUMA fallback zonelists, highatomic reserves, contiguous allocation, memory-hotplug interactions, and allocator-facing diagnostics. Higher layers such as slab, vmalloc, networking, page cache, compaction, reclaim, and memory control eventually depend on this file for page-sized backing memory.

The file also centralizes allocator policy: how GFP flags become allocation flags, when reserves are accessible, when kswapd is woken, when direct reclaim or compaction is attempted, how pages are poisoned/unpoisoned, and how free memory is accounted across migratetypes.

## Important APIs/Data Structures

Key exported allocation APIs include `__alloc_pages_noprof()`, `__alloc_frozen_pages_noprof()`, `__folio_alloc_noprof()`, `get_free_pages_noprof()`, `get_zeroed_page_noprof()`, `alloc_pages_bulk_noprof()`, `alloc_pages_exact_noprof()`, `alloc_pages_exact_nid_noprof()`, `alloc_pages_nolock_noprof()`, and the contiguous allocation APIs under `CONFIG_CONTIG_ALLOC`.

Key free APIs include `__free_pages()`, `free_pages()`, `free_pages_nolock()`, `free_frozen_pages()`, `free_frozen_pages_nolock()`, `free_unref_folios()`, `free_pages_exact()`, `free_contig_range()`, and `free_contig_frozen_range()`.

Important allocator structures used here are `struct zone`, `struct free_area`, `struct page`, `struct per_cpu_pages`, `struct per_cpu_zonestat`, `struct alloc_context`, `struct zonelist`, `struct zoneref`, `struct pglist_data`, and `struct compact_control`. Migratetypes such as `MIGRATE_MOVABLE`, `MIGRATE_RECLAIMABLE`, `MIGRATE_UNMOVABLE`, `MIGRATE_CMA`, `MIGRATE_HIGHATOMIC`, and `MIGRATE_ISOLATE` determine which freelist a page block participates in.

Internal control flags use `fpi_t`: `FPI_NONE`, `FPI_SKIP_REPORT_NOTIFY`, `FPI_TO_TAIL`, and `FPI_TRYLOCK`. These distinguish ordinary frees from reporting-preserving, tail-insertion, or trylock-only frees.

Global and per-zone policy state includes `node_states`, `gfp_allowed_mask`, `zone_names`, `sysctl_lowmem_reserve_ratio`, `percpu_pagelist_high_fraction`, `totalreserve_pages`, zone watermarks, pcp high/batch settings, highatomic reserve counts, and optional unaccepted-memory lists.

## Control Flow

The free path starts at wrappers such as `__free_pages()` or `free_frozen_pages()`. `___free_pages()` drops the page reference and either frees the compound/high-order allocation as a unit or breaks a non-compound high-order allocation into subpages. `__free_frozen_pages()` validates and scrubs state through `__free_pages_prepare()`, then either queues the page into the local per-CPU page cache or sends it directly to `free_one_page()`.

`free_one_page()` takes the zone lock unless `FPI_TRYLOCK` defers work through `zone->trylock_free_pages`. It calls `split_large_buddy()`, which feeds pageblock-sized chunks to `__free_one_page()`. `__free_one_page()` accounts free pages, repeatedly finds and merges with a free buddy when allowed, handles guard pages and migratetype mismatches, sets the final buddy order, inserts the result into the appropriate freelist, and notifies page reporting unless suppressed.

The allocation fast path is `__alloc_frozen_pages_noprof()`. It normalizes GFP flags, builds an `alloc_context`, applies no-fragment allocation flags, and calls `get_page_from_freelist()`. The freelist scan walks eligible zones, checks cpuset and dirty limits, accepts deferred/unaccepted memory when applicable, verifies watermarks, then calls `rmqueue()`.

`rmqueue()` first tries the per-CPU page cache for allowed orders via `rmqueue_pcplist()`. Empty pcp lists are refilled in bulk with `rmqueue_bulk()`, which removes pages from the buddy under the zone lock. If pcp allocation fails, `rmqueue_buddy()` pulls from the buddy allocator through `__rmqueue()`, `__rmqueue_smallest()`, and fallback/stealing paths. Allocated pages are passed through `prep_new_page()` and `post_alloc_hook()` for architecture hooks, debug pagealloc, poison/unpoison, zeroing, KASAN/KMSAN, page owner, page table checks, pgalloc tags, compound page setup, and `pfmemalloc` marking.

If the fast path fails, `__alloc_pages_slowpath()` recalculates allocation flags, wakes kswapd, retries eligible reserves, attempts direct reclaim, attempts direct compaction, handles cpuset/zonelist update races, optionally unreserves highatomic pageblocks, invokes OOM handling, and respects retry/no-retry/no-fail GFP semantics before returning a page or warning.

Per-CPU page cache control is split between pcp allocation and free helpers. `nr_pcp_alloc()` grows allocation batch size after repeated order-0 allocation; `nr_pcp_high()` and `nr_pcp_free()` decide how many cached pages to keep or drain; `free_pcppages_bulk()`, `drain_pages_zone()`, `drain_local_pages()`, and `drain_all_pages()` spill pcp lists back into the buddy.

Initialization builds zonelists with `build_all_zonelists()`, initializes boot and real pcp pagesets, computes lowmem reserves and watermarks, and registers sysctls through `page_alloc_sysctl_init()`. CPU hotplug drains and retunes pcp state, while memory hotplug can disable/reset pcp data and offline isolated pages.

Contiguous allocation under `CONFIG_CONTIG_ALLOC` isolates a PFN range, drains pcp caches, migrates pages away, verifies isolation, removes free pages from the buddy, splits or prepares the final range, and undoes isolation. The scanning wrapper searches zones for a valid contiguous PFN range before trying the range allocator.

## Dependencies

The file depends heavily on core MM headers and subsystems: zones and pages from `linux/mm.h` and `linux/mmzone.h`, memory hotplug, compaction, migration, memcg, cpusets, nodemasks, vmstat, page owner, page table checking, KASAN/KMSAN, page reporting, page shuffling, reclaim, OOM, PSI, ftrace, fault injection, cache info, and architecture page hooks.

It uses tracepoints from `trace/events/kmem.h` and `trace/events/oom.h`, allocator helpers declared in `internal.h`, page reporting helpers from `page_reporting.h`, and shuffle helpers from `shuffle.h`. Many paths are conditional on build-time options including `CONFIG_NUMA`, `CONFIG_SMP`, `CONFIG_PREEMPT_RT`, `CONFIG_COMPACTION`, `CONFIG_CMA`, `CONFIG_CONTIG_ALLOC`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_UNACCEPTED_MEMORY`, `CONFIG_MEMCG`, `CONFIG_PAGE_OWNER`, and debug/sanitizer options.

## Integration Points

Allocation APIs exported from this file are the base service used by higher-level allocators and page users. `__alloc_pages_noprof()` returns refcounted pages; `__alloc_frozen_pages_noprof()` returns pages before the normal refcount setup; `alloc_pages_nolock_noprof()` provides a best-effort trylock-only allocator for contexts that cannot block or safely take normal allocator locks.

Free-side APIs integrate with folios, page fragments, contiguous allocation, hotplug, memory failure, and page reporting. `free_frozen_pages()` is called by lower-level users that already manage page references, while `__free_pages()` is the ordinary refcount-aware wrapper.

The allocator collaborates with reclaim and compaction through kswapd wakeups, direct reclaim calls, compaction retry decisions, migration controls, and pageblock migratetypes. It collaborates with memcg after allocation by charging `__GFP_ACCOUNT` pages and freeing the page if the charge fails.

Sysctls registered under the VM namespace tune `min_free_kbytes`, watermark scaling/boosting, defragmentation mode, pcp high fraction, lowmem reserve ratios, and NUMA-specific ratios. CPU hotplug callbacks update pcp state through `page_alloc_init_cpuhp()`.

## Risks

The highest risk is concurrency around zone locks, pcp locks, CPU migration, and interrupt/NMI context. The file contains separate pinning and trylock logic for normal, SMP, and PREEMPT_RT configurations; incorrect lock usage can corrupt freelists or block unsafe contexts.

Buddy accounting is tightly coupled to migratetypes, pageblock boundaries, highatomic reserves, CMA, isolated pageblocks, and page reporting. Any mismatch between the pageblock migratetype and the freelist used for insertion/removal can produce bad free counts, broken isolation, or allocation from reserved areas.

Watermark and reserve calculations directly affect OOM behavior and reclaim pressure. Overly permissive flags can deplete emergency reserves; overly strict flags can cause premature reclaim, compaction, or allocation failure.

Page state preparation is security- and debug-sensitive. KASAN/KMSAN, poisoning, zeroing, page owner, page table check, pgalloc tagging, hardware poison, compound-page metadata, and memcg charge/uncharge ordering must remain consistent with allocation and free visibility.

The contiguous allocation path is fragile because it temporarily isolates pageblocks, migrates pages, depends on pcp drains, handles huge pages specially, and must correctly return unrequested head/tail pages to the allocator.

## Test/Build Signals

The source exposes many compile-time paths, so meaningful build coverage requires combinations with NUMA, SMP, PREEMPT_RT, CMA, CONTIG_ALLOC, MEMORY_HOTPLUG/HOTREMOVE, COMPACTION, MEMCG, PAGE_OWNER, PAGE_TABLE_CHECK, DEBUG_PAGEALLOC, KASAN/KMSAN, and UNACCEPTED_MEMORY.

Runtime signals include tracepoints such as page allocation/free events, reclaim retry traces, total reserve calculations, extfrag traces, and allocation failure warnings. Debug builds can surface `VM_BUG_ON`, `VM_WARN_ONCE`, bad page reports, page table checks, page owner state, poisoning faults, and KMSAN/KASAN reports.

Behavioral tests should exercise order-0 and high-order allocation/free, pcp refill/drain, CPU hotplug drains, memory hotplug isolate/offline paths, memcg-accounted allocation failure, GFP_ATOMIC/highatomic reserve use, direct reclaim/compaction slow paths, exact allocation/free, contiguous allocation failure and success, and nolock allocation from restricted contexts.
