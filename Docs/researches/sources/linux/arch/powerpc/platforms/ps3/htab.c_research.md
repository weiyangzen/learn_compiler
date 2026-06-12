# Research: sources/linux/arch/powerpc/platforms/ps3/htab.c

## Purpose
This file adapts the generic PowerPC hash page-table interface to the PS3 LV1 hypervisor. It provides LV1-backed insert, invalidate, and clear operations for HPTEs and installs them into `mmu_hash_ops`.

## Important APIs/Data Structures
- `ps3_hpte_insert()` inserts or replaces an HPTE using `lv1_insert_htab_entry()`.
- `ps3_hpte_updatepp()` invalidates an entry when permissions need updating, forcing the caller to reinsert.
- `ps3_hpte_invalidate()` clears a single entry with `lv1_write_htab_entry()`.
- `ps3_hpte_clear()` clears all HPTEs during kexec teardown.
- `ps3_hpte_init()` publishes the callbacks into `mmu_hash_ops`.

## Control Flow
The fast path is `ps3_hpte_insert()`. It encodes the V and R words, clears the `SECONDARY` bit before insertion because LV1 will choose among both groups itself, takes a spinlock, and calls `lv1_insert_htab_entry()`. After insertion it re-reads the containing entry block with `lv1_read_htab_entries()` to discover whether the chosen slot is in the secondary group, then returns the Linux slot encoding.

`ps3_hpte_updatepp()` does not truly rewrite permissions because `lv1_read_htab_entries()` does not return enough information to synthesize the replacement R word. Instead it validates the slot, invalidates it with `lv1_write_htab_entry()`, and returns `-1` so the higher layer will reinsert. `ps3_hpte_clear()` iterates across the full table and zeroes every entry before calling `ps3_mm_shutdown()` and `ps3_mm_vas_destroy()`.

## Dependencies
- Generic PowerPC hash MMU helpers such as `hpte_encode_v()` and `hpte_encode_r()`.
- LV1 HTAB hypercalls.
- PS3 memory-management helpers to translate Linux physical addresses into LPAR addresses.

## Integration Points
- `ps3_hpte_init()` is the bridge from PS3 platform setup into the architecture MMU hash layer.
- Kexec teardown depends on `ps3_hpte_clear()` to leave the hypervisor state clean.

## Risks
- `ps3_hpte_remove()` and `ps3_hpte_updateboltedpp()` are explicitly unimplemented.
- Permission updates are handled by invalidate-and-reinsert, which is correct but less direct and depends on callers tolerating `-1`.
- Many LV1 failures are treated as fatal `BUG()` conditions.

## Test/Build Signals
- Enabled only when the PS3 platform uses the hash MMU path.
- `ps3_hpte_init()` sets `ppc64_pft_size` from the LV1-chosen table size, linking this file to the PS3 HTAB Kconfig option.
- The kexec comments identify a real-mode teardown use case where MMU is already off.
