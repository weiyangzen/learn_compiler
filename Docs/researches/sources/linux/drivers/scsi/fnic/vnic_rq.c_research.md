# Research: sources/linux/drivers/scsi/fnic/vnic_rq.c

## Purpose
This file implements lifecycle management for vNIC receive queues: control-resource binding, descriptor ring allocation, software buffer metadata setup, MMIO initialization, enable/disable, and cleanup.

## Important APIs/Data Structures
`vnic_rq_alloc()` binds a `RES_TYPE_RQ` control block, disables the queue, allocates the coherent descriptor ring, and creates circular `vnic_rq_buf` metadata blocks. `vnic_rq_init()` programs ring base/size, completion queue index, error interrupt fields, and syncs software pointers to the hardware fetch index. `vnic_rq_enable()`, `vnic_rq_disable()`, `vnic_rq_clean()`, and `vnic_rq_free()` control runtime state and teardown.

## Control Flow
Allocation creates a circular list of buffer metadata matching descriptor indexes. Initialization uses the current device fetch index as the starting point and writes `posted_index` to match. Cleanup requires a disabled queue, invokes a caller-provided buffer cleanup callback for used descriptors, resets software pointers to current fetch index, clears posted index and descriptors, and preserves hardware alignment semantics.

## Dependencies
The file depends on `vnic_dev` resource/ring helpers, `vnic_rq.h` inline counters/service helpers, Linux coherent DMA allocation, and MMIO polling.

## Integration Points
FNIC receive paths allocate and fill RQ descriptors for inbound Ethernet/FCoE frames. CQ callbacks pair with `vnic_rq_service()` in the header to return completed buffers.

## Risks
Disable waits only 100 micro-iterations before timeout. Cleanup warns if the queue is still enabled. Incorrect fetch-index synchronization can desynchronize software buffer pointers from hardware ownership.

## Test/Build Signals
Builds validate queue control layout. Runtime signals include successful RQ resource hook, no disable timeouts, replenished receive buffers, and no dropped packets caused by descriptor starvation.
