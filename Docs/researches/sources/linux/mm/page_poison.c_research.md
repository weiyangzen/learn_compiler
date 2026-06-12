# Research: sources/linux/mm/page_poison.c

## Purpose
`page_poison.c` implements page allocator poisoning. Freed pages are filled with `PAGE_POISON`, and later allocation/unpoison checks detect corruption before reuse.

## Important APIs and Data Structures
- `_page_poisoning_enabled_early` and `_page_poisoning_enabled` are exported controls for early parameter parsing and the runtime static key.
- `__kernel_poison_pages(page, n)` poisons `n` pages.
- `__kernel_unpoison_pages(page, n)` validates poison contents.
- `__kernel_map_pages()` is a no-op fallback when architecture debug pagealloc mapping support is absent.

## Control Flow
The `page_poison=` early parameter updates the early enable flag. Poisoning maps each page with `kmap_local_page()`, disables KASAN checks for the current task, writes the poison byte pattern through a reset tag, then unmaps. Unpoisoning maps the page, checks for the first and last byte that differ from `PAGE_POISON`, emits a ratelimited corruption report, and dumps bytes, stack, and page state.

## Dependencies
The implementation depends on highmem local mapping, KASAN tag reset/disable helpers, poison constants, ratelimited printk, hex dumps, and page diagnostics.

## Integration Points
The page allocator calls these helpers when debug page poisoning is enabled. Exported enable symbols allow allocator code and other MM pieces to test or switch the feature. The fallback `__kernel_map_pages()` satisfies debug pagealloc interfaces on architectures that do not unmap freed pages.

## Risks
The corruption check runs only when poisoning was applied consistently to freed buddy pages. KASAN must be disabled around raw poison writes/checks to avoid false positives. Reports are ratelimited, so repeated corruptions can be suppressed. A single-bit difference is classified separately from broader memory corruption.

## Test/Build Signals
Build coverage depends on debug pagealloc/page poisoning and optional architecture debug pagealloc support. Runtime signals are `pagealloc: single bit error` or `pagealloc: memory corruption`, hex dumps, stack dumps, and `dump_page()` output when a poisoned page was modified.
