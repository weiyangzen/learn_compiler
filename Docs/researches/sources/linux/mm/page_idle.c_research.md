# Research: sources/linux/mm/page_idle.c

## Purpose
`page_idle.c` implements the `/sys/kernel/mm/page_idle/bitmap` interface for idle page tracking. It lets userspace mark PFNs idle and later read back which user-memory pages stayed idle after clearing hardware/software accessed state.

## Important APIs and Data Structures
- `page_idle_get_folio(pfn)` validates an online, non-tail PFN, requires an LRU folio, and takes a folio reference.
- `page_idle_clear_pte_refs()` walks reverse mappings for a folio and clears young/accessed state from PTEs or PMDs.
- `page_idle_bitmap_read()` and `page_idle_bitmap_write()` are sysfs binary attribute callbacks operating on aligned `u64` bitmap chunks.
- The bin attribute is registered as `page_idle_bitmap_attr` in the `page_idle` attribute group.

## Control Flow
Reads convert file offset/count to a PFN range, inspect each PFN, and set output bits only when the folio is still idle after clearing PTE references. Writes consume set bits from the input bitmap, acquire matching LRU folios, clear PTE references, and set the folio idle flag. Both paths periodically call `cond_resched()` while scanning.

## Dependencies
The code depends on page extension/idle flags, LRU and folio helpers, rmap walking, MMU notifier young clearing, sysfs binary attributes, memory hotplug PFN validation, and `mm_kobj`.

## Integration Points
`subsys_initcall(page_idle_init)` creates `/sys/kernel/mm/page_idle/bitmap`. The rmap callback integrates with `page_vma_mapped_walk()` to find concrete PTE/PMD mappings and with MMU notifiers to include secondary MMUs.

## Risks
Only LRU folios are tracked, so non-user, isolated, tail, or offline pages are silently ignored. The page can change identity between PFN lookup and folio reference, so the code revalidates after `folio_try_get()`. Misaligned sysfs offsets/counts fail with `-EINVAL`; writes beyond `max_pfn` fail with `-ENXIO`.

## Test/Build Signals
Build coverage requires `CONFIG_IDLE_PAGE_TRACKING` and page extension support. Runtime signals are sysfs registration failures, bitmap read/write behavior, and idle-bit transitions after memory access or reclaim interaction. WARNs indicate unexpected PMD-mapped pages without transparent huge page support.
