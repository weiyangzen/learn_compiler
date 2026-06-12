# Research: sources/linux/drivers/media/platform/ti/omap/omap_voutdef.h

## Purpose
Defines shared constants, enums, and state structures for the OMAP V4L2 video-output driver and its VRFB helper. It is the central contract for per-device state, overlay topology, VB2 buffers, rotation helpers, and VRFB DMA bookkeeping.

## Important APIs/data structures
- Constants cover bytes per pixel, tile size, maximum devices/overlays/displays/managers, min/max video dimensions, max DSS pixels per line, VRFB timeout/count, and default maximum buffer size.
- `enum dma_channel_state`, `enum dss_rotation`, and `enum vout_rotaion_type` encode DMA ownership, DSS rotation values, and whether rotation is absent or VRFB-backed.
- `struct vid_vrfb_dma` stores DMAengine channel/template state plus a waitqueue for VRFB copy completion.
- `struct omapvideo_info` describes one video output's overlay set and rotation type.
- `struct omap2video_device` aggregates the global V4L2 device, vout devices, DSS displays, overlays, and managers.
- `struct omap_vout_buffer` wraps `vb2_v4l2_buffer` with a queue node.
- `struct omap_vout_device` stores all per-node V4L2, control, DSS, VRFB, queue, ISR, and VB2 state.
- Inline helpers include `vb2_to_omap_vout_buffer()`, `is_rotation_90_or_270()`, `is_rotation_enabled()`, and `calc_rotation()`.

## Control flow
- The header itself has no runtime flow, but its state fields are initialized in `omap_vout.c`, updated by ioctl/control/VB2 callbacks, and read by DSS/VRFB setup paths.
- Rotation helpers normalize V4L2/DSS rotation state and invert 90/270 or 0/180 behavior when mirroring is active.
- `queued_buf_addr[]`, `cur_frm`, `next_frm`, `dma_queue`, `cropped_offset`, and ISR fields form the frame-advance state machine used during streaming.

## Dependencies
Includes VB2 DMA-contig, V4L2 controls, OMAP DSS, OMAP VRFB, and DMAengine headers. The structures are tightly coupled to Linux media/VB2 APIs and the legacy OMAP framebuffer/DSS interfaces.

## Integration points
Used by `omap_vout.c`, `omap_vout_vrfb.c`, and local headers. The `omap_vout_free_buffers()` declaration exposes a buffer-freeing hook, while most other interactions happen through shared struct fields.

## Risks
Many hardware and V4L2 invariants are stored as plain fields with cross-file ownership, so accidental updates can desynchronize format, crop, VRFB, and DSS state. The typo `vout_rotaion_type` is ABI-internal but easy to propagate. Fixed-size arrays depend on legacy platform limits and can be unsafe if platform enumeration returns more displays, overlays, or managers than expected.

## Test/build signals
Compilation validates type compatibility across the vout and VRFB files. Runtime signals are indirect: controls update rotation/mirror fields correctly, streaming queue state remains coherent, and VRFB/DSS helpers read expected per-device dimensions and addresses.
