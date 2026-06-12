# Research: sources/linux/mm/kmsan/init.c

## Purpose

`init.c` handles KMSAN boot-time initialization. It records early memory ranges that need metadata, allocates shadow/origin pages for reserved and kernel data mappings, attaches metadata to pages as memblock releases memory, recycles leftover held-back blocks, initializes the first task context, and finally enables KMSAN.

## Important APIs/Data Structures

- `struct start_end_pair start_end_pairs[NUM_FUTURE_RANGES]` stores early ranges awaiting metadata allocation.
- `kmsan_record_future_shadow_range()` aligns and merges future metadata ranges.
- `kmsan_init_shadow()` records reserved memory, `.data`, and `NODE_DATA()` ranges, then allocates metadata for them.
- `struct metadata_page_pair held_back[NR_PAGE_ORDERS]` holds page blocks reserved as future shadow/origin backing during memblock free.
- `kmsan_memblock_free_pages()` implements the two-held-back-blocks-for-one-real-block allocation scheme.
- `struct smallstack collect` plus `do_collection()` and `collect_split()` drain leftover held-back blocks.
- `kmsan_init_runtime()` initializes runtime state and sets `kmsan_enabled = true`.

## Control Flow

Early in boot, ranges that already contain meaningful kernel memory are recorded and merged. `kmsan_init_shadow()` allocates matching shadow and origin storage with memblock for those ranges.

As memblock hands pages to the buddy allocator, `kmsan_memblock_free_pages()` withholds the first block of a given order as shadow, the second as origin, and on the third call attaches those two blocks as metadata for the incoming real block. At the end of memblock lifetime, `kmsan_memblock_discard()` gathers leftovers, repeatedly groups blocks in threes, attaches metadata for one of them, frees that usable block, and splits remainders down to lower orders.

Finally `kmsan_init_runtime()` initializes `current`'s KMSAN context, discards leftovers, prints startup warnings, and enables runtime checking.

## Dependencies

This file depends on memblock allocation and reserved ranges, `for_each_online_node()` and `NODE_DATA()`, page allocator internals such as `__free_pages_core()`, page-order constants, kernel section symbols `_sdata`/`_edata`, and metadata setup helpers from `shadow.c`.

## Integration Points

It integrates with early mm initialization before slab is reliable, with memblock page-free callbacks, and with `kmsan_setup_meta()`/`kmsan_init_alloc_meta_for_range()` in `shadow.c`. It also establishes the global transition point that lets `core.c`, `hooks.c`, and `instrumentation.c` start acting on metadata.

## Risks

The boot-time accounting assumes roughly two metadata pages for every real page; held-back block ordering and order splitting must remain correct or pages can be released without metadata. `NUM_FUTURE_RANGES` is fixed, so unexpectedly fragmented early ranges can trigger warnings. Range merging must handle overlap and page alignment carefully. Enabling KMSAN before task context and metadata are ready would cause false reports or crashes.

## Test/Build Signals

Booting a KMSAN kernel should print the runtime startup messages and proceed without metadata warnings. Allocation KUnit tests indirectly validate that pages released by memblock have attached metadata. Build signals include successful early-init compilation without sanitizer instrumentation and references to memblock/section APIs resolving for the target architecture.
