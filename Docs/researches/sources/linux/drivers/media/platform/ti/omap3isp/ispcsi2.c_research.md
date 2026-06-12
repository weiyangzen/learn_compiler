# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispcsi2.c

## Purpose

`ispcsi2.c` implements the OMAP3 ISP CSI-2 receiver. It configures CSI-2 controller registers, maps V4L2 media-bus formats to hardware context format IDs, manages one active receive context, provides a two-pad V4L2 subdevice, optionally writes frames to memory, forwards frames to CCDC through the video port, and handles CSI-2 interrupt/status events.

## Important APIs/Data Structures

- Public entry points are `omap3isp_csi2_reset()`, `omap3isp_csi2_init()`, `omap3isp_csi2_cleanup()`, `omap3isp_csi2_register_entities()`, `omap3isp_csi2_unregister_entities()`, and `omap3isp_csi2_isr()`.
- `struct isp_csi2_device` from `ispcsi2.h` holds register-resource IDs, output flags, formats, video output node, PHY, contexts, timing, control config, stream state, waitqueue, and stop flag.
- `csi2_input_fmts[]` enumerates supported RAW10, RAW10 DPCM8, Bayer order variants, and YUYV input media-bus codes.
- `__csi2_fmt_map` is the central mapping table from media-bus format class, destination, DPCM decompression, and ISP revision to hardware format ID.
- V4L2/media integration is provided by `csi2_ops`, `csi2_pad_ops`, `csi2_video_ops`, `csi2_internal_ops`, `csi2_media_ops`, and `csi2_ispvideo_ops`.

## Control Flow

Initialization creates CSI2a unconditionally, assigns CSI2a to PHY2, initializes wait state, and registers its media/video entities. On ISP revision 15.0 it also seeds CSI2c state and assigns it to PHY1, although the cleanup path shown only cleans CSI2a entities.

Format negotiation validates sink formats, clamps dimensions to 1..8191, propagates sink to source, and allows source-side DPCM decompression when `omap3isp_video_format_info()` says the requested source code is the uncompressed form of the sink. Link setup sets `CSI2_OUTPUT_MEMORY` or `CSI2_OUTPUT_CCDC` and updates video-port control bits; multiple output pipelines are explicitly rejected.

On stream start, CSI-2 acquires the shared PHY, optionally enables SBL CSI2A write, configures receiver timing/control/context state from the external bus config and pipeline clocks, then starts immediately if a memory buffer is already queued or if forwarding only to CCDC. If memory output underruns, the video queue callback writes the new address and starts the interface/context. Stop waits for idle, disables context/interface/IRQs, releases the PHY, clears queue flags, and disables SBL.

The ISR clears top-level status, reports complex I/O and fatal status errors into `pipe->error`, ignores further work during synchronized stop, handles context-0 frame-end events, applies frame-skip countdown, reprograms format after skipped frames, and rotates memory buffers.

## Dependencies

This file depends on `isp.h` for pipelines, register helpers, SBL control, format metadata, and video queues; `ispreg.h` for CSI-2 and PHY register bitfields; `ispcsi2.h` for state; `ispcsiphy.c` for acquire/release/reset sequencing; V4L2 media-bus helpers; and Linux delay/mm primitives.

## Integration Points

CSI-2 is the media bridge from an external CSI-2 sensor to either CCDC or a capture video node. It consumes external bus config via `v4l2_subdev_to_bus_cfg(pipe->external)`, asks the sensor for `g_skip_frames`, programs PHY timing through the shared PHY state, exposes the "CSI2a" capture node through `ispvideo`, and uses `omap3isp_video_buffer_next()` for frame-end buffer rotation.

## Risks

The implementation primarily configures context 0 while the header supports eight contexts, so multi-context CSI-2 use would require substantial changes. Some code in this snapshot appears duplicated or suspicious, such as repeated `csi2_try_format()` in frame-size enumeration and duplicated comments; build testing should catch any accidental syntax drift. Stream start ignores the return value of `csi2_configure()`, so a configuration failure could be followed by partial enablement. Revision-specific format IDs for OMAP3630 user-defined data are subtle and easy to regress. Cleanup and registration focus on CSI2a despite CSI2c state initialization on revision 15.0.

## Test/Build Signals

Build signals include successful compilation of CSI-2 register macros and V4L2 subdev operations. Runtime signals include creation of the "OMAP3 ISP CSI2a" subdevice/video node, valid media links to CCDC or memory but not both unsupported paths, successful PHY acquisition/reset, correct frame skipping at stream start, no `pipe->error` from ComplexIO/OCP/ECC/FIFO status, and clean stop without module-sync timeout.
