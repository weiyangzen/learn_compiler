# Research: sources/linux/mm/highmem.c

## Purpose

`highmem.c` implements common high-memory mapping support. It manages permanent pkmap mappings for highmem pages, per-task `kmap_local` mappings, zeroing of user page segments across compound pages, and optional hashed lookup from `struct page` to virtual address.

## Important APIs/Data Structures

- Highmem counters and mapping APIs: `__nr_free_highpages()`, `__totalhigh_pages()`, `kmap_high()`, optional `kmap_high_get()`, `kunmap_high()`, and `__kmap_flush_unused()`.
- Address helpers: `__kmap_to_page()`, `page_address()`, `set_page_address()`, and `page_address_init()` when `HASHED_PAGE_VIRTUAL` is enabled.
- Local mapping APIs: `__kmap_local_pfn_prot()`, `__kmap_local_page_prot()`, `kunmap_local_indexed()`, `__kmap_local_sched_out()`, `__kmap_local_sched_in()`, and `kmap_local_fork()`.
- Data structures: `pkmap_count[]`, `pkmap_page_table`, `kmap_lock`, `current->kmap_ctrl`, `struct page_address_map`, and hashed `struct page_address_slot` buckets.
- Architecture hooks include `get_pkmap_color()`, `get_next_pkmap_nr()`, `arch_kmap_local_map_idx()`, `arch_kmap_local_set_pte()`, `arch_kmap_local_pre_unmap()`, and related post-map/unmap hooks.

## Control Flow

For permanent highmem mappings, `kmap_high()` takes `kmap_lock`, reuses an existing virtual address from `page_address()` if present, or calls `map_new_virtual()` to find a free pkmap slot. `map_new_virtual()` cycles through color-aware pkmap entries, flushes unused entries on wrap, sleeps on a color-specific wait queue when no slot is available, installs a PTE in `pkmap_page_table`, records `pkmap_count` as reserved, and binds the page to the virtual address with `set_page_address()`. `kunmap_high()` decrements the pkmap count and wakes waiters when an entry becomes unused-but-not-yet-flushed. `flush_all_zero_pkmaps()` clears count-one entries, removes page-address associations, and flushes the kernel TLB range.

`zero_user_segments()` normalizes empty ranges, iterates through each page in a compound page, locally maps pages only when a target range intersects them, zeroes one or two ranges, unmaps with `kunmap_local()`, flushes dcache for touched subpages, and asserts that the requested ranges were consumed.

For local mappings, `__kmap_local_pfn_prot()` disables migration and preemption, pushes a per-task kmap slot index, installs a fixmap PTE, stores the PTE in `current->kmap_ctrl`, then re-enables preemption while migration remains disabled. `__kmap_local_page_prot()` returns the direct `page_address()` for lowmem pages unless debug forcing is enabled, tries architecture highmap reuse, and otherwise maps by PFN. `kunmap_local_indexed()` recognizes direct or highmap addresses, otherwise clears the expected fixmap PTE, pops the per-task index, re-enables preemption, and re-enables migration.

Scheduler hooks clear local kmap PTEs on schedule-out and restore them on schedule-in using saved PTE values in `task_struct`. The optional hashed page-address code maps highmem pages to virtual addresses through a spinlock-protected bucket table keyed by `struct page`.

## Dependencies

The file depends on MM, swap, BIO/page-cache, mempool, init, hash, highmem, KGDB, vmalloc, architecture TLB flushing, fixmap/kmap sizing, and architecture-specific highmem hooks. Major code paths are controlled by `CONFIG_HIGHMEM`, `CONFIG_KMAP_LOCAL`, `CONFIG_DEBUG_KMAP_LOCAL`, `ARCH_NEEDS_KMAP_HIGH_GET`, and `HASHED_PAGE_VIRTUAL`.

## Integration Points

Highmem mapping is used by code that must temporarily access highmem pages, including page cache, block I/O, GUP test readback, zeroing helpers, and architecture context-switch code. `page_address()` and `set_page_address()` integrate pkmap state with generic page-to-virtual lookups. Scheduler entry points preserve local mappings across preemption and context switches.

## Risks

- `kmap_high()` can sleep when pkmap slots are exhausted, so it is invalid in interrupt context.
- `pkmap_count` has three states, and count one means free only after a TLB flush; incorrect transitions can reuse a stale virtual mapping.
- Local kmap nesting is bounded by `KM_MAX_IDX`; unbalanced map/unmap calls or wrong unmap order trip warnings or corrupt per-task mapping state.
- Migration is disabled for local mappings to keep virtual addresses CPU-stable; callers must keep local mappings short.
- Architecture color and PTE index hooks are subtle and must match cache aliasing and fixmap layout rules.
- `zero_user_segments()` assumes valid page-size-bounded ranges and asserts on inconsistent inputs.

## Test/Build Signals

Build with `CONFIG_HIGHMEM`, `CONFIG_KMAP_LOCAL`, `CONFIG_DEBUG_KMAP_LOCAL`, `ARCH_NEEDS_KMAP_HIGH_GET`, and `HASHED_PAGE_VIRTUAL` combinations. Runtime signals include highmem counters matching zone state, successful repeated `kmap_high()`/`kunmap_high()` under pkmap pressure, no stale TLB/page-address associations after `__kmap_flush_unused()`, balanced `kmap_local_page()`/`kunmap_local()` nesting across preemption, scheduler save/restore of local maps, and correct zeroed byte ranges plus dcache flush behavior for compound pages.
