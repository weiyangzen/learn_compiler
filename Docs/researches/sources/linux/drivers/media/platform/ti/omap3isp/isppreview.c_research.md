# Research: sources/linux/drivers/media/platform/ti/omap3isp/isppreview.c

## Purpose

`isppreview.c` implements the OMAP3 ISP preview engine: a pixel-processing subdevice that can read from CCDC or memory, apply Bayer/YUV processing blocks, and output to the resizer or memory. It owns preview parameter staging, hardware table/register programming, media pad format/crop negotiation, V4L2 controls/ioctls, input/output video nodes, stream transitions, and interrupt-side buffer rotation.

## Important APIs/Data Structures

- Public entry points are `omap3isp_preview_init()`, `omap3isp_preview_cleanup()`, entity register/unregister helpers, `omap3isp_preview_isr()`, `omap3isp_preview_isr_frame_sync()`, `omap3isp_preview_busy()`, and `omap3isp_preview_restore_context()`.
- `struct isp_prev_device` from `isppreview.h` stores subdevice/pads/formats/crop, controls, input/output selection, video nodes, double-buffered `prev_params`, stream state, waitqueue, and stop flag.
- `struct preview_update` and `update_attrs[]` map `OMAP3ISP_PREV_*` feature bits to config functions, enable functions, userspace config offsets, and internal parameter storage.
- Static default tables initialize CFA, gamma, noise filter, and luma enhancement coefficients.
- V4L2 integration is through `preview_v4l2_ops`, pad/core/video ops, control ops, media ops, and `preview_video_ops`.

## Control Flow

Initialization seeds default processing parameters, initializes the two-pad media entity, creates brightness/contrast controls, initializes sink/source formats and crop, and creates input/output video nodes with hardware-aligned bytes-per-line constraints. Userspace private preview config updates are copied into the inactive parameter bank, marked for update, and switched into active use when neither bank is busy. Brightness and contrast controls update their respective parameter bits.

Format negotiation accepts 8/10-bit grayscale and Bayer input formats, clamps input sizes by revision-specific max width and minimum processing margins, exposes YUYV/UYVY output formats, and makes source dimensions follow the sink crop. Selection operations manage the sink crop and reject crop changes while streaming.

On stream start from stopped, the module enables its subclock, configures bandwidth, input format/size, inline/out line offsets, active processing blocks, SDR/resizer output bits, averager, and Y/C byte ordering. Continuous mode enables SBL write if memory output is active and starts one-shot processing when output buffers are available. Single-shot mode enables SBL read/write according to links and starts one-shot. Stop waits for idle and disables SBL/subclock.

The ISR switches ready shadow parameters, programs pending hardware updates, refreshes input-size registers for active feature margins, rotates input/output buffers for memory paths, restarts one-shot processing for continuous mode, and wakes single-shot pipeline progression when ready.

## Dependencies

This file depends on `isp.h` for pipeline, register, SBL, subclock, and format helpers; `ispreg.h` for preview/SBL register fields; `isppreview.h` for state and public declarations; coefficient table headers in the same directory; V4L2 controls/subdev/media APIs; and `ispvideo` buffer handling.

## Integration Points

Preview sits between CCDC or memory input and resizer or memory output in the media graph. It exchanges buffers with `ispvideo`, participates in `omap3isp_pipeline_set_stream()`, consumes `omap3isp_video_format_info()` metadata, and updates SBL request-expansion fields when reading from memory. Its private ioctl `VIDIOC_OMAP3ISP_PRV_CFG` exposes processing-block configuration to userspace.

## Risks

The double-buffered parameter state is concurrency-sensitive: spinlocked busy/update bits must remain consistent across userspace config, stream configuration, and ISR programming. Margins are tied to hardware side effects of processing blocks; changing feature defaults can silently affect crop constraints and overflow prevention. Memory input requires 64-byte alignment despite TRM documenting 32 bytes. The source snapshot shows odd duplicated text/lines, including a doubled comment opener, repeated CSC offset assignment, and duplicated busy expression; build and static analysis should verify the real file is syntactically correct. Link setup rejects multiple-output pipelines, so future multi-output support needs graph and buffer model changes.

## Test/Build Signals

Build signals include successful compilation of table includes, V4L2 controls, and preview register macros. Runtime signals include "OMAP3 ISP preview" subdevice creation, input/output video node creation, valid private config ioctl copying from userspace, correct brightness/contrast controls, crop/source-format propagation, no SBL overflow at negotiated bandwidth, buffer rotation on both memory input and output, frame-sync restart after underrun, and clean stop without timeout.
