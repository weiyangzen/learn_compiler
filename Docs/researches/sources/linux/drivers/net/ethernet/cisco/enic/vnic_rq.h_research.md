# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_rq.h

## Purpose
This header defines the generic vNIC receive queue MMIO layout, buffer metadata, poll-state enum, ring helpers, and lifecycle API.

## Important APIs/Data Structures
- `struct vnic_rq_ctrl` maps receive queue control registers.
- `struct vnic_rq_buf` stores OS buffer, DMA address, descriptor pointer, index, offset, and truesize.
- `struct vnic_rq` stores vNIC pointer, descriptor ring, circular buffer blocks, and clean/use pointers.
- Inline helpers compute descriptor availability, post buffers, return descriptors, service completed buffers, and fill available descriptors.

## Control Flow
Posting stores buffer metadata, advances `to_use`, decrements software-owned descriptors, and periodically doorbells hardware every `VNIC_RQ_RETURN_RATE` descriptors with a write barrier. Service walks from `to_clean` through skipped descriptors until the completed index and optionally returns descriptors immediately.

## Dependencies
Includes PCI, netdevice, `vnic_dev.h`, and `vnic_cq.h`; descriptor formats are supplied by ENIC-specific code.

## Integration Points
Used by `vnic_rq.c`, `enic_res.h`, and `enic_rq.c` as the shared RX ring engine below ENIC packet processing.

## Risks
The ring intentionally leaves one descriptor unused; changing availability math can confuse full/empty detection. Doorbell batching trades latency for fewer MMIO writes and must stay compatible with hardware fetch behavior.

## Test/Build Signals
Compile-time coverage from generic and ENIC RX code. Runtime signals include stable RX refill, no descriptor starvation, and correct cleanup across ring wrap.
