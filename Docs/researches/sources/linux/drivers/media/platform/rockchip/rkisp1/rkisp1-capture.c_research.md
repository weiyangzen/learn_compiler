# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-capture.c

## Purpose
This file implements RKISP1 mainpath and selfpath V4L2 capture video nodes. It maps V4L2 pixel formats to memory-interface hardware formats, manages vb2 queues, programs memory-interface registers, rotates current/next/dummy buffers at frame end, coordinates pipeline start/stop, validates media links, and registers/unregisters capture devices.

## Important APIs/data structures
Important local structures are `rkisp1_capture_fmt_cfg`, `rkisp1_capture_ops`, and `rkisp1_capture_config`. Exported APIs are `rkisp1_cap_enum_mbus_codes()`, `rkisp1_capture_isr()`, `rkisp1_capture_devs_register()`, and `rkisp1_capture_devs_unregister()`. Mainpath and selfpath have separate format tables, register maps, and ops.

## Control flow
Format negotiation selects a supported `fourcc`, clamps dimensions, computes plane strides/sizes, and stores `cap->stride`. Streaming start serializes through `stream_lock`, starts the media pipeline, allocates a dummy buffer, resumes runtime PM, powers the pipeline, configures MI/data path, primes current/next buffers, enables resizer then ISP when needed, and returns queued buffers on failure. Frame-end ISR clears MI status, completes the current buffer with ISP frame sequence, loads the next buffer or dummy address, and handles stop synchronization through shadow-register stopped checks. Stop disables the pipeline in reverse and returns all buffers.

## Dependencies
This file depends on `rkisp1-common.h` for device/capture structures, register helpers, feature checks, and exported declarations. It uses vb2 DMA-contig, V4L2 ioctl/file/event helpers, media pipeline PM, runtime PM, and subdev stream calls to ISP/resizer.

## Integration points
`rkisp1-dev.c` registers capture devices and dispatches MI interrupts here. `rkisp1-isp.c` provides frame sequence and starts/stops upstream sensor/ISP. Resizer, params, and stats modules are linked by the Makefile but are outside this listed source subset.

## Risks
The local source includes duplicated initializers/declarations and an extra comment terminator near mainpath byte-swap handling, likely build blockers. Buffer rotation is sensitive to shadow-register timing and dual-path streaming. Dummy-buffer fallback prevents DMA underrun but records frame drops only when no current buffer completes.

## Test/build signals
Build should catch syntax issues and missing register macros. Runtime tests should cover mainpath and selfpath, YUV/RGB/RAW formats, single-plane and multiplanar buffers, 34-bit DMA address shifting, start/stop of one path while the other continues, link validation, and stop timeout counters.
