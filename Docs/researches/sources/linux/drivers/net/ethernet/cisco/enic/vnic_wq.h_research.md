# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_wq.h

## Purpose
This header defines the generic vNIC work queue control layout, software buffer metadata, devcmd2 controller state, inline posting/service helpers, and lifecycle API.

## Important APIs/Data Structures
- `struct vnic_wq_ctrl` maps work queue MMIO registers.
- `struct vnic_wq_buf` stores DMA/SKB metadata, descriptor pointer, SOP/CQ/compressed flags, skip count, and ring links.
- `struct vnic_wq` stores ring and circular buffer state.
- `struct devcmd2_controller` combines a WQ, command ring, result ring, color/index state, and posted pointer for firmware commands.
- Inline helpers include descriptor availability, next descriptor, doorbell, post, and service.

## Control Flow
Posting records buffer metadata, advances `to_use`, and reduces descriptor availability; callers ring the doorbell after descriptors are initialized. Service walks from `to_clean` through buffers until the completed index, invoking a caller callback and returning descriptors to software.

## Dependencies
Includes PCI, `vnic_dev.h`, and `vnic_cq.h`; generic completion descriptor type comes through CQ includes.

## Integration Points
Shared by ENIC TX code and devcmd2 command transport. Descriptor encoders in `enic_res.h` write hardware descriptors before these helpers update software state.

## Risks
The ring leaves one descriptor unused, so availability math must stay consistent. `desc_skip_cnt` affects accounting; mismatches with actual descriptor consumption can corrupt the ring. Doorbell barriers are required before hardware sees new descriptors.

## Test/Build Signals
Compile coverage from TX and devcmd2 code. Runtime TX progress and firmware command completion validate behavior.
