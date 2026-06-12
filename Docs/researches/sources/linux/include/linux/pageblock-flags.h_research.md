# Research: sources/linux/include/linux/pageblock-flags.h

## Purpose
Defines pageblock-level metadata used by the page allocator, migration, memory isolation, and compaction code. It abstracts the bit layout and helper macros for manipulating flags that apply to `pageblock_nr_pages` pages at a time.

## Important APIs/Data Structures
`enum pageblock_bits` assigns bits for migratetype, compaction skip, and optionally isolation. `MIGRATETYPE_MASK` and `MIGRATETYPE_AND_ISO_MASK` describe the packed migratetype fields. The header declares `get_pfnblock_migratetype()`, `get_pfnblock_bit()`, `set_pfnblock_bit()`, and `clear_pfnblock_bit()`. It defines `pageblock_order`, `pageblock_nr_pages`, and PFN alignment helpers.

## Control Flow
Most behavior is macro selection at compile time. HugeTLB, variable huge page size, transparent huge page, or fallback configuration chooses `pageblock_order`. Compaction helpers either delegate to PFN bit operations or compile to harmless false/no-op functions.

## Dependencies
Depends on `linux/types.h` and on allocator/MM constants such as `HUGETLB_PAGE_ORDER`, `HPAGE_PMD_ORDER`, `PAGE_BLOCK_MAX_ORDER`, `BIT()`, alignment helpers, and `struct page`.

## Integration Points
The declared accessors are implemented in page allocator code and consumed by migration, compaction, and isolation code. PFN alignment macros are shared by memory hotplug and allocator paths that need pageblock boundaries.

## Risks
The comment states that pageblock bits are assumed to align on a word; changing `__NR_PAGEBLOCK_BITS` layout without updating get/set code can corrupt flags. Configuration-dependent `pageblock_order` affects memory isolation granularity.

## Test/Build Signals
Build signals come from configurations with and without `CONFIG_COMPACTION`, `CONFIG_MEMORY_ISOLATION`, HugeTLB, and THP. Runtime signals include correct migratetype preservation during isolation and compaction skip behavior.
