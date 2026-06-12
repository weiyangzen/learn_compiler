# Research: sources/linux/drivers/scsi/snic/vnic_wq.c

## Purpose
This file implements allocation, initialization, enable/disable, cleanup, and MMIO programming for snic vNIC work queues. It backs the inline posting/service helpers in `vnic_wq.h` with resource lookup, descriptor-ring allocation, software buffer-ring construction, and hardware register setup.

## Important APIs/data structures
The file operates on `struct vnic_wq`, `struct vnic_wq_buf`, `struct vnic_dev`, `struct vnic_dev_ring`, and `struct vnic_wq_ctrl`. Internal helpers are `vnic_wq_get_ctrl()`, `vnic_wq_alloc_ring()`, and `vnic_wq_alloc_bufs()`.

Exported or externally visible functions are `svnic_wq_alloc()`, `vnic_wq_devcmd2_alloc()`, `svnic_wq_free()`, `vnic_wq_init_start()`, `svnic_wq_init()`, `svnic_wq_error_status()`, `svnic_wq_enable()`, `svnic_wq_disable()`, and `svnic_wq_clean()`.

## Control flow
Ordinary allocation through `svnic_wq_alloc()` records queue index and device, obtains the `RES_TYPE_WQ` control resource, disables the queue, allocates the descriptor ring, and builds a circular list of `struct vnic_wq_buf` entries. `vnic_wq_devcmd2_alloc()` is similar but obtains `RES_TYPE_DEVCMD2` and does not allocate the software buffer ring in this implementation.

`vnic_wq_alloc_bufs()` allocates blocks of buffer trackers, assigns each tracker its ring index and descriptor address, links trackers across blocks, wraps the final entry to block zero, and initializes both `to_use` and `to_clean`. `vnic_wq_init_start()` writes ring base, size, fetch index, posted index, completion queue index, error interrupt configuration, and clears error status. It also sets software producer/consumer pointers to the requested fetch index. `svnic_wq_init()` starts from index zero.

Disabling writes zero to `enable` and polls `running` for up to 100 microseconds. Cleaning requires the queue to be disabled, calls the caller's buffer-clean callback for every hardware-owned descriptor, resets software pointers and hardware indices/status, and clears the descriptor ring.

## Dependencies
The file includes Linux errno, types, PCI, delay, and slab allocation headers, plus `vnic_dev.h` and `vnic_wq.h`. It depends on `svnic_dev_get_res()`, `svnic_dev_alloc_desc_ring()`, `svnic_dev_free_desc_ring()`, and `svnic_dev_clear_desc_ring()` from the vNIC device layer. It uses MMIO accessors `writeq()`, `iowrite32()`, and `ioread32()`, and assumes `VNIC_PADDR_TARGET` is the required physical-address modifier for the device.

## Integration points
The file is called from snic probe/setup paths to allocate work queues after vNIC resources are discovered. It integrates with completion queues through the `cq_index` programmed in `vnic_wq_init_start()`, with error interrupt routing through `error_interrupt_enable` and `error_interrupt_offset`, and with descriptor producers/consumers through the inline APIs in `vnic_wq.h`.

## Risks
`vnic_wq_alloc_bufs()` uses `GFP_ATOMIC`; allocation failures must be handled by callers and cleanup must free partially allocated blocks. The code assumes descriptor counts do not exceed `VNIC_WQ_BUF_BLKS_MAX` capacity. `svnic_wq_clean()` uses `BUG_ON()` if called while enabled, so callers must disable successfully before cleanup. `vnic_wq_init_start()` indexes `wq->bufs` using `VNIC_WQ_BUF_BLK_ENTRIES(count)`, making descriptor-count assumptions important for small rings.

## Test/build signals
Build signals include successful linkage with the vNIC device helpers and no type mismatches for resource types. Runtime tests should cover allocation failure cleanup, queue disable timeout handling, descriptor-ring wrap, initialization from nonzero fetch/post indices, clean after outstanding descriptors, and error-status reads. Probe logs such as failed resource lookup, allocation failure, or disable timeout are key diagnostics.
