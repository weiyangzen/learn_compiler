# Research: sources/linux/include/linux/mmzone.h

## Purpose
`mmzone.h` defines the core physical memory topology used by the Linux page allocator, reclaim, NUMA, sparse memory, memory hotplug, and zone/page flag decoding code.

## Important APIs/Data Structures
Key types include `enum migratetype`, `struct free_area`, NUMA/zone/node stat enums, `enum lru_list`, LRU-generation structures, `struct lruvec`, `enum zone_watermarks`, per-CPU page/stat structures, `enum zone_type`, `struct zone`, `pg_data_t`, `struct zonelist`, `struct zoneref`, sparsemem `struct mem_section`, and section usage metadata. Important helpers include watermarks (`min_wmark_pages()`/`low_wmark_pages()`/`high_wmark_pages()`), zone span and population tests, `page_zonenum()`/`folio_zonenum()`, zone-device pgmap helpers, node/zone iteration macros, zonelist traversal helpers, sparse section conversion helpers, and PFN validity iterators.

## Control Flow
Allocator and reclaim paths classify free pages by migratetype, place them in per-order `free_area` lists or per-CPU pagesets, test zone watermarks, and scan zonelists for eligible zones. Reclaim code works through `lruvec` and optional multi-generation LRU state. Sparsemem and hotplug paths map PFNs to sections, validate subsection presence, online/offline sections, and expose `pfn_valid()`/valid-PFN iteration for callers.

## Dependencies
It depends on low-level locking, lists, wait queues, bit operations, NUMA masks, pageblock/page flag layout, atomics, `mm_types`, local locks, zswap state, size constants, and architecture page/sparsemem/mmzone definitions.

## Integration Points
This is a central contract for `mm/page_alloc.c`, reclaim/vmscan, compaction, memcg, zswap, sparsemem, memory hotplug, NUMA policy, architecture memory setup, and any subsystem that needs PFN-to-zone or page-to-node interpretation.

## Risks
Bit layout changes affect `struct page` flag decoding and can break architecture assumptions. Watermark, migratetype, or zonelist mistakes can cause allocation failures, fragmentation, CMA leaks, or hotplug/offline failures. Sparsemem PFN helpers use RCU and section flags, so invalid access can race with memory hotplug.

## Test/Build Signals
Build signals include all memory-model configurations (`FLATMEM`, `SPARSEMEM`, NUMA, HIGHMEM, ZONE_DEVICE, CMA, memory hotplug, LRU_GEN). Runtime signals include boot memory initialization, page allocation stress, compaction, reclaim, hotplug online/offline, pfn_valid iteration, and zone-device users such as DAX/HMM.
