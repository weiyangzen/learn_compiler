# Research: sources/linux/drivers/scsi/fnic/vnic_cq.c

## Purpose
This file implements allocation, MMIO initialization, cleanup, and freeing for vNIC completion queues.

## Important APIs/Data Structures
`vnic_cq_alloc()` binds a `struct vnic_cq` to a `RES_TYPE_CQ` resource and allocates its descriptor ring. `vnic_cq_init()` programs ring base, size, color/flow-control settings, interrupt settings, and optional message address into `struct vnic_cq_ctrl`. `vnic_cq_clean()` resets software cleanup state and hardware head/tail/color registers.

## Control Flow
Driver setup calls `vnic_cq_alloc()`, then `vnic_cq_init()` with queue and interrupt policy. During teardown, queues are quiesced by higher layers, then `vnic_cq_clean()` or `vnic_cq_free()` clears state and releases coherent DMA memory.

## Dependencies
The implementation depends on `vnic_dev_get_res()`, `vnic_dev_alloc_desc_ring()`, `vnic_dev_free_desc_ring()`, `vnic_dev_clear_desc_ring()`, and MMIO accessors.

## Integration Points
It is consumed by FNIC work, receive, and copy completion paths. The polling/service logic is inline in `vnic_cq.h`, while this file handles lifecycle and hardware programming.

## Risks
Incorrect initialization of color, head, or tail can make CQ service miss entries or replay stale entries. The file assumes callers avoid freeing active rings.

## Test/Build Signals
Compile coverage confirms resource and control-structure layout. Runtime signals include successful queue bring-up, interrupt delivery, and stable completion processing after reset/clean cycles.
