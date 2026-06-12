# Research: sources/linux/drivers/infiniband/hw/hfi1/exp_rcv.h

## Purpose

This header defines expected receive and KDETH TID bitfield helpers, TID group data structures, receive-array write-combining fill support, and expected receive group lifecycle declarations.

## Important APIs/Data Structures

- `EXP_TID_*` masks, shifts, and helper macros encode/decode expected TID entries.
- `KDETH_*` masks, shifts, and helper macros read or update KDETH header fields such as offset, TID, TID control, interrupt, SH, KVER, JKEY, and HCRC bytes.
- `struct tid_group` tracks a group list node, base receive index, group size, used count, and allocation map.
- `rcv_array_wc_fill()` writes an empty receive array entry through write-combining memory when available.
- Inline list helpers add, remove, move, and pop TID groups from `struct exp_tid_set`.
- `create_tid()`, `hfi1_tid_group_to_idx()`, and `hfi1_idx_to_tid_group()` convert between receive entries, encoded TIDs, group pointers, and group indexes.

## Control Flow

The header's inline flow is list and bitfield manipulation. TID allocation code can pop a free group, mark entries used, encode receive entries into hardware TID values, update KDETH templates, fill unused RcvArray entries, and move groups between available, used, and full sets.

## Dependencies

- Includes `hfi.h` for HFI1 context, device, and expected receive set definitions.
- Uses Linux list, endian, writeq, and write-combining flush helpers through driver headers.
- Implemented lifecycle functions live in `exp_rcv.c`.

## Integration Points

- Expected receive context allocation uses `hfi1_alloc_ctxt_rcv_groups()` and the group list helpers.
- User expected receive and TID RDMA logic uses the TID and KDETH field macros for registration and packet template updates.
- Receive array programming uses `rcv_array_wc_fill()` and `create_tid()` to communicate expected receive entries to hardware.

## Risks

- Bitfield macros must match hardware/KDETH layout; wrong shifts or masks corrupt packet headers or receive-array entries.
- `tid_group_pop()` assumes the set is non-empty and will dereference the first list entry without checking.
- Pointer/index conversion assumes `grp` points inside `rcd->groups`.
- Write-combining fills are conditional on device presence and `rcvarray_wc`; callers must not assume a hardware write always occurred.

## Test/Build Signals

- Build signal covers TID/KDETH macro use in expected receive and TID RDMA code.
- Runtime signals include correct TID registration, successful expected receive data placement, absence of KDETH TID/HCRC errors, and stable group counts during allocation/free.
