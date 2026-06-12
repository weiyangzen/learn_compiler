# Research: sources/linux/drivers/media/platform/verisilicon/hantro_drv.c

## Purpose
`hantro_drv.c` is the platform/V4L2 mem2mem driver core. It registers the Hantro VPU platform driver, discovers resources from device tree, creates encoder/decoder video devices and media entities, initializes queues and controls, schedules jobs, handles watchdog completion, and bridges IRQ completion back into V4L2 buffer state.

## Important APIs/Data Structures
- Module parameter `hantro_debug` controls driver debug output used by helpers in `hantro.h`.
- `hantro_get_ctrl()` fetches the current V4L2 control payload from a context control handler.
- `hantro_get_ref()` looks up a capture buffer by timestamp and returns the decode-buffer DMA address, including postprocessor indirection.
- `hantro_job_finish_no_pm()`, `hantro_job_finish()`, `hantro_irq_done()`, and `hantro_watchdog()` complete mem2mem jobs and update buffer states.
- `hantro_start_prepare_run()` and `hantro_end_prepare_run()` bracket codec register programming with request-control setup/completion and postprocessor enable/disable.
- `queue_init()` configures output and capture vb2 queues with DMA-contig memory, request support on the output queue, and `struct hantro_decoded_buffer` for capture buffers.
- `controls[]` declares JPEG, MPEG-2, VP8, H.264, HEVC, VP9, and AV1 stateless controls and codec-specific control ops.
- `of_hantro_match[]` binds compatible strings to variant descriptors.

## Control Flow
Probe allocates `hantro_dev`, matches a variant, disables unsupported duplicate cores, obtains clocks/resets/MMIO/IRQs, sets a 32-bit DMA coherent mask, initializes runtime PM, registers V4L2 and media devices, creates a shared or private mem2mem scheduler, and adds encoder/decoder video nodes depending on variant formats. Opening a node allocates `hantro_ctx`, determines allowed codecs from the media entity role, initializes a mem2mem context and queues, resets formats, and installs controls. When V4L2 schedules a job, `device_run()` resumes runtime PM, enables clocks, copies metadata, and calls the selected codec `.run()`. The codec starts hardware; IRQ handlers call `hantro_irq_done()`, while the watchdog calls reset and completes with error on timeout.

## Dependencies
This file depends on Linux platform/OF/runtime-PM/clock/reset APIs, V4L2 mem2mem, media-controller entities, videobuf2 DMA-contig, `hantro_v4l2.h`, `hantro.h`, and `hantro_hw.h`. It expects variant descriptors and IRQ handlers to be linked from platform-specific Hantro files.

## Integration Points
- Codec files integrate through `ctx->codec_ops->run/done/reset` and the prepare helpers.
- Register IRQ handlers from G1/G2/H1 variants invoke `hantro_irq_done()`.
- V4L2 ioctl logic in `hantro_v4l2.h`/related source selects formats and codec ops consumed here.
- Shared-device variants can reuse another core's `v4l2_m2m_dev` through `hantro_get_v4l2_m2m_dev()`.

## Risks
- In `device_run()`, failures after `pm_runtime_resume_and_get()` or `clk_bulk_enable()` jump to `hantro_job_finish_no_pm()`, so PM/clock unwinding depends on where the failure occurred; this path deserves careful audit when changing `.run()` behavior.
- The multicore workaround exposes only the first compatible available node; device-tree ordering affects which core is visible until real multicore support exists.
- Control validation is intentionally narrow: H.264 rejects non-8-bit and chroma formats above 4:2:0, HEVC accepts 8/10-bit, VP9 only profile 0, AV1 8/10-bit.
- Media-entity registration has several cleanup paths; adding entities or links must preserve reverse-order teardown.

## Test/Build Signals
- Build coverage should include `CONFIG_VIDEO_HANTRO_*` variants and stateless codec controls.
- Runtime signals include `/dev/video*` registration logs, media graph registration, request API validation, EOS event delivery on draining, watchdog timeout logs, and buffer states from decode/encode jobs.
