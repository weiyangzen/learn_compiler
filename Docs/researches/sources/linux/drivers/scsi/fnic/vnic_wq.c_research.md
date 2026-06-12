# Research: sources/linux/drivers/scsi/fnic/vnic_wq.c

## Purpose
This file implements lifecycle and MMIO programming for generic vNIC work queues, including the special WQ used by the devcmd2 firmware-command interface.

## Important APIs/Data Structures
Internal helpers bind control resources and allocate rings/buffer metadata. `vnic_wq_alloc()` binds a `RES_TYPE_WQ`, disables the queue, allocates the descriptor ring, and builds circular `vnic_wq_buf` metadata. `vnic_wq_devcmd2_alloc()` binds `RES_TYPE_DEVCMD2` and allocates only the ring needed for devcmd2. `vnic_wq_init_start()` initializes a WQ from caller-provided fetch/posted indexes. `vnic_wq_init()` initializes a normal queue from zero. `vnic_wq_enable()`, `vnic_wq_disable()`, `vnic_wq_error_status()`, `vnic_wq_clean()`, and `vnic_wq_free()` manage runtime state.

## Control Flow
Allocation constructs descriptor metadata in blocks of 64 and links them circularly. Initialization writes ring base, size, indexes, CQ index, and error interrupt controls. Normal posting is inline in `vnic_wq.h`; this file handles setup and reset. Cleanup requires a disabled queue, calls a buffer cleanup callback for descriptors still owned by hardware, resets pointers/indexes, clears error status, and zeroes descriptors.

## Dependencies
It depends on `vnic_dev` resource and descriptor-ring helpers, `vnic_wq.h` inline counters, Linux DMA allocation, MMIO accessors, and short udelay polling.

## Integration Points
FNIC transmit queues and the devcmd2 command path use this implementation. `vnic_dev.c` depends on `vnic_wq_devcmd2_alloc()` and `vnic_wq_init_start()` to initialize firmware command rings.

## Risks
Disable timeout is short and returns `-ETIMEDOUT` if hardware does not clear `running`. `vnic_wq_devcmd2_alloc()` intentionally does not allocate buffer metadata, so normal WQ inline helpers requiring `bufs` must not be used on that path except as initialized by the devcmd2-specific flow.

## Test/Build Signals
Builds validate both normal WQ and devcmd2 users. Runtime signals include successful WQ resource hooks, devcmd2 initialization, no disable timeout logs, and proper buffer cleanup on reset.
