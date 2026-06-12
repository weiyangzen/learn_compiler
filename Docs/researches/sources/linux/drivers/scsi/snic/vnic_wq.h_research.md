# Research: sources/linux/drivers/scsi/snic/vnic_wq.h

## Purpose
This header defines the snic vNIC work-queue control register layout, software queue state, per-descriptor buffer tracking, and inline helpers for posting and servicing work-queue descriptors. It is the primary interface between higher-level snic transmit/FCoE request code and the vNIC descriptor ring.

## Important APIs/data structures
`struct vnic_wq_ctrl` mirrors the work-queue MMIO control block: ring base and size, posted and fetch indices, completion queue index, enable/running flags, DCA value, and error interrupt/status registers. `struct vnic_wq_buf` tracks one ring descriptor's DMA address, OS buffer pointer, length, index, start-of-packet marker, descriptor pointer, and next ring node. `struct vnic_wq` ties the queue index, `struct vnic_dev`, control registers, descriptor ring, buffer blocks, producer/consumer pointers, and outstanding packet count together.

Inline APIs include `svnic_wq_desc_avail()`, `svnic_wq_desc_used()`, `svnic_wq_next_desc()`, `svnic_wq_post()`, and `svnic_wq_service()`. External APIs declared here include allocation/free, devcmd2 allocation, initialization, enable/disable, error-status, and clean helpers.

## Control flow
Posting starts when a caller obtains the descriptor pointer from `svnic_wq_next_desc()` and fills the hardware descriptor. The caller then invokes `svnic_wq_post()`, which records buffer metadata, advances `to_use`, decrements software descriptor availability, and, for end-of-packet descriptors, issues a write memory barrier before writing the next index to `ctrl->posted_index`.

Completion service begins at `to_clean`. `svnic_wq_service()` calls the provided `buf_service()` callback for each descriptor up to and including `completed_index`, increments `desc_avail`, and advances `to_clean`. The function assumes the completion index and callback correspond to descriptors already owned by hardware.

## Dependencies
The header includes `<linux/pci.h>`, `vnic_dev.h`, and `vnic_cq.h`. It depends on `struct vnic_dev_ring` allocation/clear semantics, `struct cq_desc` completion descriptors, Linux MMIO accessors, DMA address types, and write memory barriers.

## Integration points
`vnic_wq.c` implements the non-inline operations declared here. Descriptor-format headers such as `wq_enet_desc.h` are used with `svnic_wq_next_desc()` before posting. Higher snic code integrates a work queue with completion queues by passing a `cq_index` to `svnic_wq_init()` and by invoking `svnic_wq_service()` from completion processing.

## Risks
`svnic_wq_post()` only notifies hardware on end-of-packet; multi-descriptor packets must set `eop` correctly or descriptors can remain invisible. The memory barrier before `posted_index` is required to prevent hardware from fetching stale descriptor contents. `svnic_wq_service()` has an unbounded loop until `completed_index` matches, so corrupt completion indices or stale queue state can walk the ring indefinitely. The header also contains a duplicate `VNIC_WQ_BUF_BLKS_NEEDED` macro definition.

## Test/build signals
Build signals include successful compilation of queue users and no mismatches between callback signatures and `struct cq_desc`. Runtime validation should exercise single- and multi-descriptor postings, completion cleanup across ring wrap, descriptor availability accounting, and queue service after error or reset. Hardware should observe initialized descriptors only after the posted-index write.
