# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_wq.h

## Purpose
This header exposes ENIC transmit completion and buffer cleanup entry points.

## Important APIs/Data Structures
- `enic_free_wq_buf()` frees a WQ buffer's DMA mapping and SKB.
- `enic_wq_cq_service()` drains TX completion queue work for a CQ index and budget.

## Control Flow
No executable flow exists in the header. It defines the interface used by ENIC core paths to service and clean transmit rings.

## Dependencies
Requires including code to know `struct enic`, `struct vnic_wq`, and `struct vnic_wq_buf`.

## Integration Points
Included by ENIC transmit/NAPI/cleanup code and paired with generic `vnic_wq` queue handling.

## Risks
The minimal header has no include guard and relies on include order, so accidental multiple inclusion or missing type declarations can surface as build issues.

## Test/Build Signals
Compilation of ENIC objects confirms prototype consistency; runtime TX completion behavior validates the implementation.
