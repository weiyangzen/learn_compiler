# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_wq.c

## Purpose
This file implements generic vNIC work/transmit queue allocation, initialization, enable/disable, cleanup, and the special devcmd2 WQ allocation path.

## Important APIs/Data Structures
- `vnic_wq_alloc()` and `vnic_wq_alloc_with_type()` bind WQ resources, allocate descriptor rings, and build buffer metadata.
- `enic_wq_devcmd2_alloc()` allocates a WQ over `RES_TYPE_DEVCMD2` for firmware command transport.
- `enic_wq_init_start()` and `vnic_wq_init()` program queue MMIO registers and set software pointers.
- `vnic_wq_enable()`, `vnic_wq_disable()`, `vnic_wq_clean()`, and `vnic_wq_free()` manage lifecycle.

## Control Flow
Allocation disables hardware, creates a coherent descriptor ring, and links `vnic_wq_buf` blocks into a circular doubly linked list. Initialization writes ring base/size, fetch/posted indexes, CQ index, and error interrupt settings. Disable waits up to 1000 polling iterations for `running` to clear. Cleanup services all used buffers with a caller callback, resets pointers/registers, and clears descriptors.

## Dependencies
Depends on `vnic_dev` resource/ring helpers, `vnic_wq.h`, PCI DMA, delay/allocation helpers, and ENIC logging.

## Integration Points
Used by ENIC TX resource setup and by `vnic_dev.c` devcmd2 initialization. ENIC TX posting uses the inline helpers in `vnic_wq.h` and completion service uses `vnic_wq_service()`.

## Risks
Buffer block linking must correctly wrap at arbitrary ring sizes up to 16384. Disable timeout handling is important for reset/teardown; callers must not free rings while hardware still owns descriptors.

## Test/Build Signals
Build validates generic WQ and devcmd2 users. Runtime signs include successful TX completions, devcmd2 command operation, and absence of WQ disable timeout logs.
