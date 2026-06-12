# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_mps.c

## Purpose
This file wraps Chelsio MPS MAC filter allocation, update, and free operations with a driver-side reference list. It prevents duplicate users of the same hardware MAC filter index from freeing the hardware entry while other software users still hold references.

## Important APIs/Data Structures
- `cxgb4_alloc_mac_filt()` calls `t4_alloc_mac_filt()` and records successful TCAM indices in `adap->mps_ref`.
- `cxgb4_free_mac_filt()` decrements the matching reference and only calls `t4_free_mac_filt()` when the last reference drops.
- `cxgb4_update_mac_filt()` updates a VI MAC filter with `cxgb4_change_mac()` and then tracks the returned TCAM index.
- `cxgb4_init_mps_ref_entries()` and `cxgb4_free_mps_ref_entries()` initialize and release `adapter.mps_ref`.
- `struct mps_entries_ref` is not defined here, but this file uses its `addr`, `mask`, `idx`, `refcnt`, and `list` fields.

## Control Flow
Allocation first asks firmware/hardware for MAC filters. For every non-`0xffff` index returned, `cxgb4_mps_ref_inc()` either increments an existing list entry with that index or allocates a new reference object containing the address, mask, index, and refcount. If any reference allocation fails, `cxgb4_alloc_mac_filt()` frees all requested MAC filters through its wrapper and returns `-ENOMEM`.

Freeing walks by MAC address and mask under `mps_ref_lock`. A nonzero remaining reference returns `-EBUSY` internally and suppresses the hardware free. The public free API still returns the requested address count unless the actual hardware free fails.

## Dependencies
The implementation depends on `cxgb4.h` for adapter, port, MPS reference, allocation helper, and low-level `t4_*`/`cxgb4_change_mac()` declarations. It also uses kernel list, spinlock, refcount, and Ethernet address helpers via included driver headers.

## Integration Points
This is used by cxgb4 MAC address programming paths that need shared ownership of MPS entries, including VI MAC updates and filter allocation/free flows. It stores state in `struct adapter`, so adapter initialization and teardown must call the init/free helpers in the normal device lifetime.

## Risks
Reference lookup for increment is by TCAM index, while decrement lookup is by address and mask. If a hardware index is reused with a different address without corresponding cleanup, references could become inconsistent. `cxgb4_update_mac_filt()` increments the new index but does not decrement the previous index in this file, so callers must handle old filter ownership correctly. Cleanup frees all reference entries without hardware operations, so it assumes hardware teardown has already made remaining references irrelevant.

## Test/Build Signals
Build coverage requires `cxgb4.h` to provide `struct mps_entries_ref` and allocation helpers. Runtime signals are MAC filter add/delete paths not leaking MPS entries, no premature filter deletion with shared MAC entries, and no `-ENOMEM` regression when unwinding partial allocation.
