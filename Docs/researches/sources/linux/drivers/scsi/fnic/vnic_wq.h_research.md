# Research: sources/linux/drivers/scsi/fnic/vnic_wq.h

## Purpose
This header defines generic vNIC work-queue register layout, software metadata, inline posting/completion helpers, and lifecycle function declarations.

## Important APIs/Data Structures
`struct vnic_wq_ctrl` mirrors the WQ MMIO block. `struct vnic_wq_buf` tracks per-descriptor OS buffer, DMA address, length, SOP marker, index, and descriptor pointer. `struct vnic_wq` owns the control block, coherent ring, circular buffer metadata, and software use/clean pointers. Inline helpers include `vnic_wq_desc_avail()`, `vnic_wq_desc_used()`, `vnic_wq_next_desc()`, `vnic_wq_post()`, and `vnic_wq_service()`.

## Control Flow
Transmit code obtains a descriptor, fills it, then calls `vnic_wq_post()`. Posting stores buffer metadata, advances `to_use`, decrements availability, and only writes hardware `posted_index` on EOP after a write barrier. Completion service walks from `to_clean` through the completed index, invokes a callback for each descriptor, returns availability, and advances cleanup pointers.

## Dependencies
The header depends on `vnic_dev.h`, `vnic_cq.h`, Linux PCI types, and implementation in `vnic_wq.c`. Symbol aliases prevent FNIC/ENIC collisions.

## Integration Points
FNIC FCoE transmit, copy-command support, and devcmd2 initialization use WQ concepts. Completion callbacks receive CQ descriptors and WQ buffer metadata together.

## Risks
Only EOP posts update the hardware index, so multi-descriptor packets must set EOP correctly. The alias `vnic_wq_next_desc` maps to `fni_cwq_next_desc`, which appears intentionally namespaced but is easy to mistype or misread.

## Test/Build Signals
Build signals include successful inline expansion in WQ users. Runtime signals are correct TX completion, no descriptor leaks, and balanced `desc_avail` across post/service cycles.
