# Research: sources/linux/drivers/media/platform/chips-media/coda/coda-common.c

## Purpose

`coda-common.c` is the main platform and V4L2 mem2mem driver layer for the CODA VPU. It declares supported codecs and video-device personalities for each CODA product, implements V4L2 ioctls, buffer queues, controls, mem2mem scheduling, open/release, firmware loading, hardware initialization, platform probe/remove, runtime PM, and video-device registration. It delegates codec-engine work to context operations from `coda-bit.c` and `coda-jpeg.c`.

## Important APIs/Data Structures

- Module parameters: `coda_debug`, `disable_tiling`, `disable_vdoa`, and `enable_bwb` tune debug logging, tiled frame maps, VDOA use, and CODA960 BWB behavior.
- Register helpers `coda_write()`, `coda_read()`, and `coda_write_base()` are shared by the listed CODA files; `coda_write_base()` derives Y/Cb/Cr DMA plane bases from `struct coda_q_data`.
- `struct coda_codec` arrays (`codadx6_codecs`, `codahx4_codecs`, `coda7_codecs`, `coda9_codecs`) express legal source/destination fourcc pairs and max dimensions.
- `struct coda_video_device` instances describe each `/dev/video*` personality: encoder/decoder type, operation table, direct/non-BIT operation, and source/destination format lists.
- V4L2 ioctl table `coda_ioctl_ops` covers capability, format negotiation, buffer lifecycle, selection, encoder/decoder commands, frame intervals/sizes, stream parameters, and event subscription.
- V4L2 mem2mem hooks `coda_device_run()`, `coda_job_ready()`, and `coda_job_abort()` queue asynchronous work, gate scheduling, and mark aborts.
- VB2 hooks `coda_queue_setup()`, `coda_buf_prepare()`, `coda_buf_queue()`, `coda_start_streaming()`, and `coda_stop_streaming()` connect userspace queues to the underlying CODA context ops.
- Platform descriptors in `coda_devdata[]` bind device-tree compatible strings to firmware names, product IDs, codec sets, video-device lists, work/temp/IRAM sizes.

## Control Flow

Probe allocates `struct coda_dev`, obtains clocks, I/O registers, BIT IRQ, CODA960 JPEG IRQ, reset control, IRAM pool, optional VDOA data, and registers the V4L2 device. It allocates per-device work/temp/IRAM buffers, creates an ordered workqueue, enables runtime PM, and starts asynchronous firmware request. `coda_fw_callback()` walks fallback firmware names, copies/reorders firmware into `codebuf`, initializes hardware, checks firmware compatibility, initializes the mem2mem core, and registers the product-specific video devices.

Open allocates a `struct coda_ctx`, assigns an instance ID, creates debugfs context state, selects the `coda_video_device`, chooses BIT vs direct mode, initializes work items and V4L2 file handles, powers/clocks the hardware, sets defaults, initializes mem2mem queues through the selected ops, and installs controls. Release ends BIT decoder streams if necessary, releases the mem2mem context, destroys VDOA context, runs sequence-end work, frees controls/clocks/runtime PM references, calls the operation-specific release hook, removes debugfs, and frees the instance.

Format negotiation uses `coda_try_pixelformat()`, `coda_find_codec()`, `coda_try_fmt()`, and the capture/output wrappers to clamp dimensions, estimate compressed buffer sizes, enforce decoder output geometry, select JPEG scaling/subsampling, and decide whether tiled output can use VDOA. `coda_s_fmt()` stores chosen format and rectangle data, selects linear/tiled GDI map type, configures VDOA if usable, and sets codec selection for encoders or decoders.

Queueing is split by operation type. For BIT decoders, `coda_buf_queue()` immediately pushes compressed output buffers into the bitstream ring through `coda_fill_bitstream()`, parses H.264 SPS profile/level when possible, and can run early sequence initialization to emit source-change events. Non-bitstream and encoder paths queue buffers directly to mem2mem. `coda_start_streaming()` handles pre-streamon decoder bitstream fill, JPEG header probing/subsampling updates, paired queue startup, GOP/reset state, MB error counter reset, and finally invokes `ctx->ops->start_streaming()`. `coda_stop_streaming()` marks EOS, returns queued buffers with error, runs sequence teardown, clears metadata/FIFO state, and resets hold/abort flags.

The mem2mem scheduler calls `coda_device_run()`, which queues `pic_run_work`. That worker serializes buffer and device mutexes, invokes `ctx->ops->prepare_run()`, waits up to one second for IRQ completion, calls timeout or finish hooks, queues sequence teardown if aborting or both queues stopped, and completes the mem2mem job. `coda_job_ready()` enforces source/destination availability and, for BIT decoders, checks hold state, reorder/VDOA internal frame pressure, minimum metadata/source-buffer availability, and bitstream prefetch distance.

Control handling translates V4L2 controls into `ctx->params` fields, with change flags for parameters that can be applied mid-stream. Encoder controls include bitrate, GOP, H.264 QP/profile/level/deblocking/rate control, MPEG-4 QP/profile/level, slice mode, force-keyframe, VBV, and JPEG quality/restart. Decoder controls expose parsed profile/level values and a read-only CODA macroblock error counter. EOS and source-change events are queued through V4L2 file handles.

## Dependencies

The file depends on Linux platform, OF, firmware, runtime PM, clocks, reset, debugfs, genalloc IRAM, IRQ, DMA, V4L2, V4L2 mem2mem, V4L2 controls/events/ioctls, and videobuf2. It uses helpers exported by the listed CODA files: BIT/JPEG context ops, IRQ handlers, firmware check/reset, bitstream fill/flush/EOS helpers, H.264/MPEG-2/MPEG-4 profile parsing, JPEG header/quality helpers, and GDI/VDOA setup.

## Integration Points

`coda-common.c` is the integration hub. It registers video devices that point to `coda_bit_encode_ops`, `coda_bit_decode_ops`, `coda9_jpeg_encode_ops`, or `coda9_jpeg_decode_ops`. It exposes shared register/DMA helpers to `coda-bit.c`, `coda-gdi.c`, and `coda-jpeg.c`. It routes BIT and JPEG IRQs to their respective handlers, configures firmware-visible device buffers, and uses codec helper files to update V4L2 profile/level controls from parsed streams.

## Risks

- Format negotiation must keep source, destination, crop/compose rectangles, codec selection, tiling, and VDOA state consistent; mismatches fail at streamon or produce wrong plane layout.
- `coda_job_ready()` assumes metadata exists when BIT decoder checks prefetch distance; list state must be maintained by bitstream code.
- Firmware fallback and asynchronous registration can leave partially initialized devices; error paths must release buffers, PM references, and video nodes in the right order.
- Runtime PM resume reinitializes hardware when firmware is loaded; stale per-context state after power loss would be hazardous if sequence state were assumed to survive.
- JPEG probing during streamon accepts invalid first buffers so errors surface during device run; callers must not rely on streamon alone as validation.
- The continued-fraction timeperframe approximation is low-level arithmetic; changes could produce invalid CODA frame-rate register values.

## Test/Build Signals

Build signals include successful compilation with V4L2 mem2mem, videobuf2 DMA-contig/vmalloc, firmware loading, reset, debugfs, PM, and OF support. Runtime validation should show firmware load and `Initialized <product>` logs, registered video devices matching the SoC, correct `v4l2-compliance` behavior for ioctls/events/queueing, successful streamon/off for both queues, source-change events for decoder sequence init, EOS on encoder/decoder stop, and stable suspend/resume with firmware-backed hardware reinitialization.
