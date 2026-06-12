# Research: sources/linux/drivers/scsi/fnic/vnic_cq.h

## Purpose
This header declares vNIC completion queue state, control-register layout, lifecycle APIs, and the inline CQ service loop.

## Important APIs/Data Structures
`struct vnic_cq_ctrl` mirrors the device completion queue MMIO block. `struct vnic_cq` stores the owning `vnic_dev`, DMA ring, current cleanup index, and expected color. `vnic_cq_service()` decodes `struct cq_desc` entries and calls a caller-supplied `q_service()` callback until the color bit indicates no more work or the work budget is exhausted.

## Control Flow
The service loop reads the descriptor at `to_clean`, decodes type/color/queue/completed index, dispatches it, advances and wraps `to_clean`, toggles `last_color` on wrap, and returns work done.

## Dependencies
It depends on `cq_desc.h` descriptor decoding, `vnic_dev.h` ring state, and the lifecycle implementation in `vnic_cq.c`. Symbol-renaming macros avoid clashes with the Cisco ENIC driver when both are built in.

## Integration Points
FNIC interrupt/NAPI-like completion handlers use `vnic_cq_service()` to fan completions back to WQ/RQ/copy-WQ service callbacks.

## Risks
The color-bit protocol is sensitive to initialization and wrap behavior. Callback return values can stop servicing early, so callers must reschedule or preserve budget semantics.

## Test/Build Signals
Builds validate callback signatures and register layout. Runtime completion progress, absence of stuck interrupts, and correct queue index dispatch are the primary signals.
