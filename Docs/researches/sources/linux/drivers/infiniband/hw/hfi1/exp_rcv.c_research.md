# Research: sources/linux/drivers/infiniband/hw/hfi1/exp_rcv.c

## Purpose

This file manages expected receive TID group list initialization, allocation, and cleanup for an HFI1 receive context.

## Important APIs/Data Structures

- `hfi1_exp_tid_set_init()` initializes an `exp_tid_set` list and count.
- `hfi1_exp_tid_group_init()` initializes the available, used, and full TID group sets on an `hfi1_ctxtdata`.
- `hfi1_alloc_ctxt_rcv_groups()` allocates and populates the per-context `struct tid_group` array.
- `hfi1_free_ctxt_rcv_groups()` frees the group array, resets lists, and clears hardware/software TIDs for the context.

## Control Flow

- Allocation computes `ngroups = expected_count / group_size`, allocates the group array on the context NUMA node, then walks the expected receive index range in group-size increments.
- Each group is initialized with a base TID index and size and appended to `rcd->tid_group_list`.
- Freeing releases the array, nulls the pointer, reinitializes all sets to empty, and calls `hfi1_clear_tids()`.

## Dependencies

- Includes `exp_rcv.h` for TID group definitions and inline list helpers.
- Includes `trace.h`, though this file does not emit trace calls directly.
- Depends on `struct hfi1_ctxtdata`, `struct hfi1_devdata`, receive entry group sizing, NUMA id, and `hfi1_clear_tids()` from the broader driver.

## Integration Points

- Expected receive setup uses these functions when creating kernel contexts or base user contexts that own expected receive entries.
- User expected receive and TID RDMA paths consume the initialized group lists to allocate, move, and free TID groups.
- Cleanup is part of context teardown and prevents stale receive array TIDs.

## Risks

- `expected_count` must be divisible by `group_size` or leftover expected entries are not represented by a group.
- Group list counts must stay synchronized with list operations; later allocators depend on the count and list contents matching.
- Cleanup is intended for kernel contexts and base user contexts; calling it for the wrong context type could clear TIDs still in use.

## Test/Build Signals

- Build signal checks the list helper and TID group declarations.
- Runtime signals include successful expected receive context setup, correct number of groups, empty/used/full list transitions in TID registration, and no stale TID entries after context teardown.
