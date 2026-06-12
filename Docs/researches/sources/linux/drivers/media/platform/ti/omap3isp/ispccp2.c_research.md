# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispccp2.c

## Purpose

`ispccp2.c` implements the OMAP3 ISP CSI1/CCP2 receiver bridge. It can receive RAW Bayer data from an external sensor through the CCP2/CSI1 physical interface and forward it to the CCDC over the video port, or read an input frame from memory in single-shot mode and forward it through the same internal path. It owns the CCP2 V4L2 subdevice, the memory-input video node, hardware register programming, link setup, streaming transitions, and interrupt-side buffer advancement.

## Important APIs/Data Structures

- Public entry points are `omap3isp_ccp2_init()`, `omap3isp_ccp2_cleanup()`, `omap3isp_ccp2_register_entities()`, `omap3isp_ccp2_unregister_entities()`, and `omap3isp_ccp2_isr()`.
- `struct isp_ccp2_device` from `ispccp2.h` is the persistent state: subdevice, two pads, active formats, selected input/output, logical-channel config, memory-channel config, `video_in`, optional CSI PHY, regulator, stream state, waitqueue, and stop flag.
- `ccp2_fmts[]` limits the sink to `MEDIA_BUS_FMT_SGRBG10_1X10` and `MEDIA_BUS_FMT_SGRBG10_DPCM8_1X8`.
- `ccp2_sd_ops`, `ccp2_sd_pad_ops`, `ccp2_sd_video_ops`, `ccp2_media_ops`, and `ccp2_video_ops` bind the implementation into the V4L2, media-controller, and ispvideo frameworks.

## Control Flow

Initialization sets wait queues, chooses a regulator/PHY based on ISP revision, initializes media/video entities, then soft-resets the CCP2 block. Link setup records whether the sink is fed by memory or a sensor and whether the source is linked to CCDC. Pad format setting clamps dimensions according to sensor-input or memory-input limits, propagates sink format to source, and forces source output to uncompressed RAW10.

Streaming has three paths. Continuous streaming acquires the CSI PHY when present, configures physical bus parameters from external bus config, configures the video port and logical channel, dumps registers under debug, and enables the interface plus regulator. Single-shot memory streaming programs LCM registers, enables SBL CSI1 read, and enables the memory channel. Stop waits for module idle, disables memory or sensor path hardware, disables SBL as needed, and releases the PHY.

The ISR clears logical-channel and memory-channel interrupt status first, marks the pipeline in error on LCx or OCP failures, and advances queued memory input buffers on LCM EOF. In single-shot mode it can restart the pipeline when all modules are ready.

## Dependencies

The file depends on `isp.h` helpers for register access, pipeline state, SBL control, and device conversion; `ispreg.h` for CCP2 register offsets and bitfields; `ispccp2.h` for state definitions; Linux regulator APIs; V4L2 subdev/media APIs; and `omap3isp_csiphy_acquire()`/`omap3isp_csiphy_release()` from `ispcsiphy.c` when a shared CSI PHY is used.

## Integration Points

CCP2 is a media graph bridge between a sensor or memory input and the CCDC. It consumes external bus configuration through `v4l2_subdev_to_bus_cfg(pipe->external)`, asks the upstream sensor for skipped top lines, uses `omap3isp_video_buffer_next()` to rotate memory input buffers, and participates in `omap3isp_pipeline_set_stream()` readiness decisions. Hardware constants come almost entirely from `ispreg.h`; persistent declarations are in `ispccp2.h`.

## Risks

Revision-specific behavior is significant: OMAP34xx can require `vdds_csib`, OMAP36xx uses shared CSI PHYs, and video-port divisor encoding changes for revision 15.0. The link-setup code uses a documented "FIXME" hack that folds remote subdev-ness into the pad index. Source-pad format behavior currently assumes no CCP2 write-to-memory support and always reports RAW10. Memory input alignment is intentionally conservative because of unusual LCM/DPCM requirements; changing bpl alignment or padding could break DMA reads. `ccp2_s_stream()` calls `ccp2_if_configure()` without checking its return in the continuous path, which can hide configuration failure before enabling.

## Test/Build Signals

Build coverage should compile this file with the OMAP3 ISP media driver and validate that `ispreg.h` bitfields still match register writes. Runtime signals include successful media entity registration for "OMAP3 ISP CCP2", link validation through V4L2, successful regulator/PHY acquisition, absence of LCx/OCP debug errors in `omap3isp_ccp2_isr()`, correct buffer turnover on memory single-shot EOF, and clean stop without module-sync timeout.
