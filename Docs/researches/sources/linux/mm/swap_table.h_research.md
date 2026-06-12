# Research: sources/linux/mm/swap_table.h

## Purpose

`swap_table.h` defines the compact per-cluster swap table format used by the swap allocator and swap cache. Each swap slot is represented by one atomic long that can encode free state, cached folio PFN, swapped-out shadow value, bad-slot reservation, and a small inline swap count with optional overflow handled by the owning cluster.

## Important APIs/Data Structures

- `struct swap_table` is an array of `atomic_long_t entries[SWAPFILE_CLUSTER]`, one table per swap cluster.
- `SWP_TABLE_USE_PAGE` selects whether a table exactly fits in one page or uses a slab cache.
- Entry encodings: `SWP_TB_NULL`, `SWP_TB_SHADOW_MARK`, `SWP_TB_PFN_MARK`, `SWP_TB_BAD`, PFN marker masks, and high-bit count masks/shifts.
- Constructors: `null_to_swp_tb()`, `pfn_to_swp_tb()`, `folio_to_swp_tb()`, and `shadow_to_swp_tb()`.
- Type checks: `swp_tb_is_null()`, `swp_tb_is_folio()`, `swp_tb_is_shadow()`, `swp_tb_is_bad()`, and `swp_tb_is_countable()`.
- Decoders/count helpers: `swp_tb_to_folio()`, `swp_tb_to_shadow()`, `__swp_tb_get_count()`, `swp_tb_get_count()`, and `__swp_tb_mk_count()`.
- Table accessors: `__swap_table_set()`, `__swap_table_xchg()`, `__swap_table_get()`, and lockless `swap_table_get()`.

## Control Flow

Swapfile initialization allocates a `struct swap_table` for clusters that need slot state. Allocation paths store PFN entries when a folio is added to swap cache. Swapout/unmap paths increment the inline count through helpers in `swapfile.c`; if the inline count reaches `SWP_TB_COUNT_MAX`, the cluster's `extend_table` stores the true count. Swap-cache deletion converts PFN entries back to shadow entries, preserving counts. Slot freeing converts countable shadow entries with final references to `SWP_TB_NULL`. Bad swap header, bad-page, or EOF padding slots are set to `SWP_TB_BAD`.

The accessor model distinguishes locked and RCU lookups. Writers call `__swap_table_set()` or `__swap_table_xchg()` while holding the cluster lock, with lockdep assertions. Readers that already hold the lock use `__swap_table_get()`. General cache lookups call `swap_table_get()`, which takes an RCU read section, tolerates a NULL table pointer as free, and reads the atomic slot value.

## Dependencies

This header depends on RCU pointer rules, atomic long operations, `SWAPFILE_CLUSTER` and `struct swap_cluster_info` from `swap.h`, PFN/folio conversion helpers, XArray value encoding, and architecture physical address bit definitions (`MAX_POSSIBLE_PHYSMEM_BITS` or `MAX_PHYSMEM_BITS`) to reserve enough PFN bits.

## Integration Points

`swapfile.c` uses the table to allocate, free, duplicate, decrement, reclaim, and mark swap slots. `swap_state.c` uses it to identify cached folios and shadows for swap cache lookup/add/delete. `swap.h` exposes cluster locking and table pointers to both users. The encoding also carries workingset shadow values and memcg ID data embedded in the shadow value.

## Risks

- The bit layout is tight: PFN bits, marker bits, and count bits must fit in `unsigned long`; build-time checks catch some invalid layouts.
- Shadow entries reuse XA_VALUE encoding, so callers must only pass valid value pointers or NULL placeholders.
- Inline count saturation requires `ci->extend_table`; failing to allocate it returns `-ENOMEM` from duplication paths.
- `SWP_TB_BAD` is intentionally not countable; treating bad slots like free or shadow entries would corrupt swap header/hole protection.
- Lockless readers can see stale RCU-protected tables and must validate entry type and folio refcount before use.

## Test/Build Signals

Build coverage should include architectures with different physical address widths and configurations where `struct swap_table` does or does not fit exactly in a page. Runtime signals include successful bad-slot masking during swapon, no warnings from entry type/count assertions, correct swap count overflow and shrink back below `SWP_TB_COUNT_MAX`, safe cache lookup under swapoff RCU grace periods, and accurate conversion among null, shadow, PFN, and bad entry states.
