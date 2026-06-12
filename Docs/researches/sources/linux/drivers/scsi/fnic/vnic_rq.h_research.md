# Research: sources/linux/drivers/scsi/fnic/vnic_rq.h

## Purpose
This header defines vNIC receive queue register layout, software state, inline posting/service helpers, and lifecycle declarations.

## Important APIs/Data Structures
`struct vnic_rq_ctrl` mirrors RQ MMIO registers. `struct vnic_rq_buf` stores per-descriptor OS buffer, DMA address, length, index, and descriptor pointer. `struct vnic_rq` owns ring state, circular metadata blocks, software use/clean pointers, and packet counters. Inline APIs include descriptor availability/used counters, next descriptor/index helpers, `vnic_rq_post()`, `vnic_rq_posting_soon()`, `vnic_rq_return_descs()`, `vnic_rq_service()`, and `vnic_rq_fill()`.

## Control Flow
Buffer-fill code repeatedly gets the next descriptor, encodes it, and calls `vnic_rq_post()`. The post path advances `to_use`, decrements software availability, and periodically writes hardware `posted_index` after a write barrier. Completion service walks from `to_clean` through skipped descriptors until the completed index and optionally returns descriptors immediately.

## Dependencies
It depends on `vnic_dev.h`, `vnic_cq.h`, Linux PCI types, and implementation functions in `vnic_rq.c`. Symbol aliases avoid collisions with ENIC.

## Integration Points
Receive buffer management, CQ completion handlers, and FNIC frame receive code use this header to coordinate RQ ownership.

## Risks
`VNIC_RQ_RETURN_RATE` batches posted-index updates, so callers must handle the final descriptors or call code that forces visibility when needed. Service callbacks must correctly handle skipped descriptors.

## Test/Build Signals
Build validation covers inline users. Runtime signals include stable receive refill, correct CQ completed-index handling, and no leaked DMA buffers on cleanup.
