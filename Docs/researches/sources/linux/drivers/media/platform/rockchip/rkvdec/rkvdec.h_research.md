# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec.h

## Purpose

This header defines the shared RKVDEC driver model used by the core, codec backends, and RCB manager. It describes device/context state, coded and decoded format descriptors, variant operations, codec operation callbacks, auxiliary DMA buffers, image-format classes, and exported helper functions.

## Important APIs/Data Structures

- `struct rkvdec_dev` stores V4L2/media objects, MMIO mappings, clocks, watchdog, SRAM/IOMMU state, and selected variant.
- `struct rkvdec_ctx` stores per-file formats, controls, image format, RCB config, COLMV offset, codec private state, and HEVC extended-RPS flags.
- `struct rkvdec_coded_fmt_ops` is the backend interface for format adjustment, stream start/stop, frame run, completion, control validation, and image-format derivation.
- `struct rkvdec_decoded_buffer` extends mem2mem buffers with VP9 reference metadata.
- `struct rkvdec_variant` captures SoC-specific format sets, RCB sizing, register behavior, quirks, and ops.

## Control Flow

The core allocates `struct rkvdec_ctx` on open, assigns defaults from variant format descriptors, and calls backend ops during stream and job lifetimes. Codec backends allocate `ctx->priv` in `start()`, consume helpers such as `rkvdec_run_preamble()`, and free private state in `stop()`.

## Dependencies

The header depends on Linux platform, clock, waitqueue, and videodev headers plus V4L2 controls, device, ioctl, mem2mem, and vb2 DMA-contig APIs. It forward-declares `struct rkvdec_rcb_config` and exports codec ops implemented in other files.

## Integration Points

Every RKVDEC source file in this subset includes or relies on this header. It is the contract between `rkvdec.c`, H.264/HEVC/VP9 backends, and RCB allocation, and it defines the symbols used by variant tables.

## Risks

Changing shared structs affects several backends and can break private-state casting or buffer layout assumptions. `struct rkvdec_decoded_buffer` requires the V4L2 mem2mem buffer to remain first. Bitfield flags for HEVC RPS controls encode request history and are easy to misuse across stream resets.

## Test/Build Signals

Build signals are broad: any mismatch appears across core and backend compilation. Runtime signals include correct context allocation/release, backend selection through variant tables, VP9 reference metadata retention, and stable decode across stream start/stop cycles.
