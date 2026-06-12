# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_rq.h

## Purpose
This small header exposes the ENIC receive-queue operations used outside `enic_rq.c`.

## Important APIs/Data Structures
- `enic_rq_cq_service()` drains receive CQ entries for a given CQ and budget.
- `enic_rq_alloc_buf()` fills one RQ descriptor with a receive buffer.
- `enic_free_rq_buf()` releases one posted RQ buffer.

## Control Flow
The header itself has no executable control flow; it defines the call boundary between ENIC open/NAPI/cleanup code and the receive implementation.

## Dependencies
The prototypes require `struct enic`, `struct vnic_rq`, and `struct vnic_rq_buf` definitions from including translation units.

## Integration Points
Used by ENIC core code when filling RQs, polling receive completions, and cleaning receive rings.

## Risks
Because there are no include guards or direct includes in this minimal header, it relies on include order. Prototype drift from `enic_rq.c` would break consumers at compile time.

## Test/Build Signals
Compilation of ENIC objects is the primary signal; runtime behavior is covered through receive queue setup, NAPI poll, and cleanup paths.
