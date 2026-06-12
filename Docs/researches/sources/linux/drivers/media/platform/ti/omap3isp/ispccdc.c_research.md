# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispccdc.c

## Purpose
Implements the OMAP3 ISP CCDC subdevice, the front-end capture and formatting block. It validates and propagates sink/source formats, configures raw/YUV input synchronization and bridge behavior, manages memory and video-port outputs, handles lens shading compensation and faulty-pixel/black-level controls, services frame interrupts, and exposes a capture video node for direct CCDC memory output.

## Important APIs/data structures
- `ccdc_fmts[]` lists accepted sink media-bus codes: grayscale, Bayer 8/10/12-bit variants, and YUYV/UYVY 8-bit buses.
- Public functions include `omap3isp_ccdc_init()`, `omap3isp_ccdc_cleanup()`, `omap3isp_ccdc_register_entities()`, `omap3isp_ccdc_unregister_entities()`, `omap3isp_ccdc_busy()`, `omap3isp_ccdc_isr()`, `omap3isp_ccdc_restore_context()`, and `omap3isp_ccdc_max_rate()`.
- LSC state uses `struct ispccdc_lsc`, `struct ispccdc_lsc_config_req`, DMA-coherent tables, a request/free queue, and `LSC_STATE_*`.
- CCDC runtime state lives in `struct isp_ccdc_device`: subdev/pads/formats/crop, selected input/output bitmasks, `isp_video video_out`, control state, LSC/FPC DMA memory, stream state, locks, waitqueue, stopping state, and underrun state.
- V4L2 subdev ops cover private ioctl configuration, frame-sync event subscription, `s_stream`, pad format/selection enumeration and mutation, and link validation.

## Control flow
- Initialization sets locks/waitqueue/default clamp update, initializes the V4L2 subdev with three pads, initializes default 4096x4096 SGRBG10 formats, creates the capture video node, and sets CCDC output capture constraints.
- Link setup chooses one active input from parallel, CSI2A, CSI2C, or CCP2B and enforces a single output target among memory, preview/statistics video port, or resizer.
- Format setting validates sink codes and dimensions, resets crop on sink changes, propagates output formatter and video-port formats, handles YUV 2x8 to 1x16 conversion for OF output, truncates VP raw formats to 10 bits, and rejects YUV on VP by setting code 0.
- `ccdc_configure()` runs on stream start. It identifies the upstream sensor and bus config, computes lane-shifter depth, configures ISP bridge and sync interface, sets write/resizer routing, selects Bayer color pattern, programs VD interrupts, crop geometry, memory line offsets, packing/byte swap, VP format, LSC pending request, and deferred controls.
- `ccdc_set_stream()` enables CCDC subclock and hardware configuration on first start, enables SBL write resources for memory output, starts immediately when possible, stops through `ccdc_disable()`, disables SBL/subclock resources, and updates stream state.
- VD1/VD0/LSC/HS-VS interrupts coordinate stopping, LSC reconfiguration, frame-sync events, BT.656 special cases, buffer completion, underrun restart, and singleshot restarts. `ccdc_isr_buffer()` waits for CCDC/SBL idle, completes the next output buffer through `omap3isp_video_buffer_next()`, sets the next output address, and cancels the pipeline on hardware idle failure.
- Private `VIDIOC_OMAP3ISP_CCDC_CFG` copies user configuration for A-law, LPF, black clamp, black compensation, FPC, and LSC. LSC requests allocate DMA-coherent tables and apply at safe frame boundaries.

## Dependencies
Depends on the ISP core register/SBL/subclock/pipeline helpers, V4L2 subdev/media APIs, V4L2 events, local `ispvideo` buffer handling, `omap3isp_video_format_info()`, DMA coherent allocation and sg tables, user-copy helpers, waitqueues, workqueues, and OMAP3 ISP register definitions.

## Integration points
The ISP core initializes, registers, links, streams, restores, and dispatches interrupts to CCDC. CSI2/CCP2/parallel sensors feed the sink pad; CCDC output formatter can feed memory or resizer; video port feeds preview and statistics modules. The `isp_video` capture node queues buffers into `ccdc_video_queue()`, and pipeline helpers use CCDC busy/max-rate state.

## Risks
LSC has complex concurrency across ioctl context, VD1/VD0 interrupts, LSC_DONE interrupts, and workqueue freeing; request/active/free queue transitions are high risk. Stop sequencing depends on frame interrupts and can timeout, leaving the core to mark modules crashed or reset later. BT.656 mode has special interrupt behavior and restart paths. Format propagation uses code 0 to mean unsupported VP output, which consumers must handle correctly. User-provided FPC/LSC table sizes and DMA allocations are sensitive to validation mistakes.

## Test/build signals
Build coverage comes from the OMAP3 ISP composite object. Runtime signals include CCDC subdev and video node registration, media link setup enforcing single input/output, pad format/crop enumeration and propagation, successful stream start/stop in memory, preview, and resizer paths, frame-sync events, buffer completion with field handling, LSC/FPC ioctl behavior, no CCDC stop timeouts, and no SBL/LSC prefetch errors during stress.
