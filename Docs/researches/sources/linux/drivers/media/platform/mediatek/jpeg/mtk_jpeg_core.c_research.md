# Research: sources/linux/drivers/media/platform/mediatek/jpeg/mtk_jpeg_core.c

## Purpose
This file implements the MediaTek JPEG V4L2 mem2mem codec core. It supports JPEG encode and decode variants, single-core and multi-core hardware scheduling, format negotiation, vb2 queue management, runtime PM, IRQ completion, timeout handling, and platform-driver registration.

## Important APIs/Data Structures
- Format tables `mtk_jpeg_enc_formats` and `mtk_jpeg_dec_formats` describe JPEG, NV12M, NV21M, YUYV, YVYU, YUV420M, and YUV422M capabilities.
- `mtk_jpeg_variant` instances select formats, queue ops, IRQ handlers, reset callbacks, mem2mem ops, ioctl ops, default queue formats, multicore mode, worker callbacks, and 34-bit DMA support.
- Per-context state uses `mtk_jpeg_ctx`, `mtk_jpeg_q_data`, `mtk_jpeg_src_buf`, and decode parameters parsed from the JPEG bitstream.
- Single-core paths use `jpeg->reg_base`, `jpeg->job_timeout_work`, and `jpeg->hw_lock`.
- Multi-core paths use per-component encoder/decoder devices, `hw_state`, `hw_param`, `hw_wq`, and `hw_rdy`.
- Main callback tables include encoder/decoder ioctl ops, encoder/decoder vb2 ops, four mem2mem ops tables, file ops, PM ops, and the platform driver.

## Control Flow
Probe allocates `mtk_jpeg_dev`, reads OF match data, populates child platform devices, initializes either single-core MMIO/IRQ/clocks or multi-core workqueue state, registers the V4L2 device, initializes the mem2mem scheduler, allocates/registers a video device, and enables runtime PM.

Open allocates a context, initializes V4L2 file-handle and mem2mem queues, installs JPEG encoder controls when the capture format is JPEG, and sets default queue parameters. Queueing decode output parses JPEG headers, records bitstream size, detects initial source-change information, updates queue data, and queues V4L2 source-change events. Device-run callbacks program hardware directly for single-core variants or dispatch ordered work for multi-core variants. IRQ handlers cancel timeout work, read hardware status, set payload sizes, complete buffers, finish mem2mem jobs, and release runtime PM.

## Dependencies
- V4L2 mem2mem, event, ioctl, and vb2 DMA-contig APIs.
- MediaTek JPEG encoder/decoder hardware helper headers and decode parser.
- Linux platform, OF, runtime PM, clocks, IRQ, MMIO, workqueue, spinlock, and module APIs.

## Integration Points
- OF compatible strings select decode or encode variants for `mt8173`, `mt2701`, generic encoder, and `mt8195` multi-core encoder/decoder.
- Child platform devices are populated for multi-core hardware components.
- User space integrates through a mem2mem multiplanar video node with encoder/decoder command ioctls, source-change events, selections, and standard streaming buffer ioctls.
- Hardware programming is delegated to helper functions such as `mtk_jpeg_set_enc_src()`, `mtk_jpeg_dec_set_config()`, `mtk_jpeg_enc_start()`, and `mtk_jpeg_dec_start()`.

## Risks
- The sampled source contains apparent syntax hazards: a duplicated parameter line in `mtk_jpeg_try_fmt_mplane()` and an extra opening brace in `mtk_jpeg_dec_job_ready()`.
- Multi-core scheduling relies on atomic hardware-ready counters and wait queues; error paths must always release hardware state and increment readiness.
- Source-change handling requires userspace to acknowledge by stream-off; queue data intentionally remains old until that point.
- Timeout work resets hardware and completes buffers as errors, so races with IRQ completion need careful cancellation behavior.
- EXIF support inflates JPEG payload size during buffer prepare and must match userspace allocation expectations.

## Test/Build Signals
- Build with `CONFIG_VIDEO_MEDIATEK_JPEG` and all OF variants compiled.
- Compile output should catch the syntax hazards noted above if present in the active tree.
- Runtime validation should cover encode controls, decode header parse failures, source resolution changes, single-core IRQ completion, multi-core worker scheduling, timeout recovery, runtime PM suspend/resume, and 34-bit DMA variants.
