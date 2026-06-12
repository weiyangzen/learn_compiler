# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-rcb.h

## Purpose

This header defines the public RCB allocation contract for the Rockchip RKVDEC driver. It lets RKVDEC variants describe scratch buffer sizes in terms of decoded picture width or height and gives codec backends a small accessor API for the buffers allocated by `rkvdec-rcb.c`.

## Important APIs/Data Structures

- `enum rcb_axis` selects whether an RCB entry scales with `PIC_WIDTH` or `PIC_HEIGHT`.
- `struct rcb_size_info` stores the per-buffer multiplier and axis used by the allocator.
- `rkvdec_allocate_rcb()` and `rkvdec_free_rcb()` bracket stream lifetime allocation.
- `rkvdec_rcb_buf_dma_addr()`, `rkvdec_rcb_buf_size()`, and `rkvdec_rcb_buf_count()` expose register-facing metadata.
- `struct rkvdec_ctx` is forward-declared so this header can be included without pulling in the whole driver state model.

## Control Flow

Variant tables in `rkvdec.c` provide arrays of `struct rcb_size_info`. During output queue stream-on, the core passes those arrays into `rkvdec_allocate_rcb()`. Codec-specific `run()` paths then query count, address, and size while preparing registers. Stream-off calls `rkvdec_free_rcb()`.

## Dependencies

The header only depends on `<linux/types.h>` for fixed-width and DMA types. Its functions depend at link time on `rkvdec-rcb.c` and on `rkvdec.h` definitions for context and auxiliary buffer layout.

## Integration Points

VDPU381 register programming consumes only the RCB base address array, while VDPU383 consumes both address and size. `rkvdec_variant` carries the size-info table, which makes this header part of the variant abstraction rather than a codec-specific interface.

## Risks

The header does not encode maximum RCB counts. Callers must ensure their variant table length fits the corresponding hardware register arrays. The API also exposes raw index-based access without bounds checks in the prototype contract, so invalid IDs become caller bugs.

## Test/Build Signals

Successful builds prove the VDPU381/VDPU383 backends and core agree on prototypes. Runtime validation is visible through stable H.264/HEVC decode on variants with RCB size tables and absence of RCB-related IOMMU or DMA allocation failures.
