# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_clu.c

## Purpose
This file implements the VSP1 Cubic Look-Up Table entity. It exposes a V4L2 subdevice with custom controls for a 17x17x17 color table and 2D/3D mode, then uploads table updates through display-list bodies.

## Important APIs/data structures
- `struct vsp1_clu` stores the common entity, control handler, cached YUV mode, spinlock, mode, pending CLU display-list body, and body pool.
- `CLU_SIZE` is `17 * 17 * 17` table entries.
- Custom controls `V4L2_CID_VSP1_CLU_TABLE` and `V4L2_CID_VSP1_CLU_MODE` update table contents and 2D/3D mode.
- `clu_configure_stream()` caches whether the sink format is AYUV.
- `clu_configure_frame()` writes CLU control bits and attaches any pending table upload body to the committed display list.

## Control flow
Control updates allocate a display-list body from the CLU pool, write the CLU address register followed by all table values, swap it into `clu->clu` under a spinlock, and release the old local reference. Per frame, the entity enables CLU, selects 2D mode only when requested and the stream is YUV, consumes one pending table body, adds it to the display list, and releases its local reference.

## Dependencies
It depends on `vsp1.h`, `vsp1_clu.h`, and display-list APIs. It uses V4L2 custom controls, media-bus formats, device-managed allocation, spinlocks, and CLU register definitions.

## Integration points
`vsp1_drv.c` creates CLU when the feature flag is set. Pipelines call CLU entity operations through the common entity dispatcher. Userspace can update controls through the subdevice control handler when the UAPI graph exposes CLU.

## Risks
Table updates require a free body from a pool of three; exhaustion returns `-ENOMEM`. A new control update can replace a pending table before it reaches hardware. 2D mode is silently limited to YUV streams. The control callback ignores the return from `clu_set_table()`, so allocation failure may not propagate through `clu_s_ctrl()`.

## Test/build signals
Build signals include custom control and display-list APIs resolving. Runtime signals include CLU entity creation, successful table control setup, no table body pool starvation, correct ARGB/AHSV/AYUV format negotiation, and visible color-table effects after frame commits.
