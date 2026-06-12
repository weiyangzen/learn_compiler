# Research: sources/linux/drivers/scsi/fnic/vnic_wq_copy.c

## Purpose
This file implements lifecycle management for the FNIC copy work queue, a simplified WQ variant used for `fcpio_host_req` descriptors.

## Important APIs/Data Structures
`vnic_wq_copy_alloc()` binds a copy WQ to a `RES_TYPE_WQ` control resource, resets software indexes, disables the queue, and allocates a descriptor ring. `vnic_wq_copy_init()` programs ring base/size, fetch/posted indexes, CQ index, and error interrupt fields. `vnic_wq_copy_enable()`, `vnic_wq_copy_disable()`, `vnic_wq_copy_clean()`, and `vnic_wq_copy_free()` manage runtime lifecycle.

## Control Flow
The queue is disabled before allocation/use. Initialization starts fetch and posted indexes at zero. Posting and servicing are inline in `vnic_wq_copy.h`. Cleanup asserts the queue is disabled, services all in-use descriptors with an optional cleanup callback, resets indexes and hardware registers, clears error status, and zeroes the ring.

## Dependencies
It depends on `vnic_wq_copy.h`, generic `vnic_wq_ctrl` register layout, `vnic_dev_get_res()`, descriptor ring helpers, and MMIO/delay primitives.

## Integration Points
FNIC uses this for firmware/SCSI copy work requests and pairs it with `vnic_cq_copy_service()` completions.

## Risks
Disable returns `-ENODEV` after timeout rather than `-ETIMEDOUT`, which callers must interpret carefully. Cleanup relies on `vnic_wq_copy_desc_in_use()` and `to_use_index`/`to_clean_index` consistency.

## Test/Build Signals
Builds validate FCPIO descriptor usage. Runtime signals include successful copy-WQ allocation, no disable timeout logs, and completion callbacks draining all posted requests.
