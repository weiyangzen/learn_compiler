# Research: sources/linux/mm/swap_cgroup.c

## Purpose

`swap_cgroup.c` records memory-cgroup IDs for swap entries. It provides compact per-swapfile maps used to associate swapped-out slots with memcg ownership, clear those associations when slots are freed or swapped in, and allocate/free the maps during swapon and swapoff.

## Important APIs/Data Structures

- `struct swap_cgroup` wraps one `atomic_t ids` word that packs multiple unsigned-short memcg IDs.
- `struct swap_cgroup_ctrl` stores the map pointer for one swap type, with one controller in `swap_cgroup_ctrl[MAX_SWAPFILES]`.
- Packing constants: `ID_PER_SC`, `ID_SHIFT`, and `ID_MASK` describe how many memcg IDs fit in one atomic word and how each offset maps to bit position.
- Internal helpers: `__swap_cgroup_id_lookup()` reads one packed ID and `__swap_cgroup_id_xchg()` atomically replaces one packed ID with a cmpxchg loop.
- Public operations: `swap_cgroup_record()`, `swap_cgroup_clear()`, `lookup_swap_cgroup_id()`, `swap_cgroup_swapon()`, and `swap_cgroup_swapoff()`.

## Control Flow

`swap_cgroup_swapon()` is called for a swap type after swap cluster setup. If memcg accounting is disabled, it returns success without allocating anything. Otherwise it allocates a zeroed vector large enough to hold all swap offsets, locks `swap_cgroup_mutex`, publishes the map pointer for the type, and returns.

During swapout, `swap_cgroup_record()` takes the first swap entry and the folio being charged. It derives the number of entries from `folio_nr_pages()`, walks the contiguous offset range, and atomically exchanges each packed ID from zero to the supplied memcg ID. It asserts that every old ID was zero, because the entries must not have been charged already.

When swap entries are uncharged, `swap_cgroup_clear()` walks a range, atomically replaces each ID with zero, and asserts that all entries in the range had the same nonzero previous ID. It returns the old ID so higher-level accounting can identify what was cleared.

`lookup_swap_cgroup_id()` returns zero when memcg is disabled; otherwise it indexes the map for the entry's swap type and extracts the ID for the entry offset. `swap_cgroup_swapoff()` clears the controller pointer under the mutex and frees the map with `vfree()`.

## Dependencies

This file depends on `linux/swap_cgroup.h`, vmalloc allocation, memcg enabled/disabled checks, `swp_type()` and `swp_offset()` from swapops, atomic integer operations, and `MAX_SWAPFILES`. It assumes swapfile lifecycle code serializes swapon/swapoff and that slot ranges passed to record/clear are valid.

## Integration Points

`swapfile.c` calls `swap_cgroup_swapon()` during successful swapon setup and `swap_cgroup_swapoff()` during swapoff cleanup and error unwind. Swap accounting paths call `swap_cgroup_record()` when a folio receives swap charge and `swap_cgroup_clear()` when entries are uncharged. Lookup supports memcg swap charge ownership recovery during swapin or slot accounting.

## Risks

- The map pointer is not checked for NULL in record/clear/lookup when memcg is enabled; callers must only use valid active swap types.
- Packed updates rely on atomic cmpxchg preserving neighboring IDs in the same word; non-atomic stores would corrupt adjacent offsets.
- `swap_cgroup_clear()` assumes all entries in the range belong to the same memcg ID and trips `VM_BUG_ON` if accounting state diverges.
- A folio range must map to contiguous swap entries; mismatched folio size or entry range would record/clear the wrong IDs.
- The per-type pointer update is mutex-protected, but individual lookups rely on swap device lifetime serialization from higher layers.

## Test/Build Signals

Build coverage should include memcg swap accounting enabled and disabled. Runtime signals include successful swapon allocation for large swapfiles, graceful `-ENOMEM` when the cgroup map cannot be allocated, no `VM_BUG_ON` during multi-page folio record/clear, zero lookup results with memcg disabled, and no stale IDs after swapoff frees the map.
