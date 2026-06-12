# Research: sources/linux/drivers/gpu/drm/meson/meson_rdma.c

## Purpose

This file implements a minimal helper for the Meson VPU register DMA engine. It allocates a coherent descriptor buffer and uses RDMA channel 1 to replay register writes on VSYNC, primarily for synchronized G12A AFBC decoder updates.

## Important APIs/Data Structures

- `meson_rdma_init()` allocates a 4 KiB coherent buffer if needed, resets RDMA hardware, and configures burst settings.
- `meson_rdma_free()` stops RDMA and releases the coherent buffer.
- `meson_rdma_setup()` configures channel 1 for write operations without address increment.
- `meson_rdma_stop()` clears channel 1 IRQ and stops channel 1 triggers.
- `meson_rdma_reset()` stops the channel and clears the descriptor offset.
- `meson_rdma_writel_sync()` appends a `(register, value)` descriptor and writes the same value immediately.
- `meson_rdma_flush()` points channel 1 at the descriptor buffer, sets the end address, triggers on VSYNC, and resets the software offset.

## Control Flow

Users initialize RDMA, call setup, then accumulate register writes through `meson_rdma_writel_sync`. Each call records the logical register number and value in `priv->rdma.addr` while also programming the hardware immediately. Flush stops any previous channel operation, writes DMA start/end addresses for channel 1, enables VSYNC triggering, and clears the descriptor cursor for the next batch.

## Dependencies

The file depends on coherent DMA allocation, Meson DRM private state, Meson register definitions for RDMA registers and bit fields, and `_REG()` address conversion.

## Integration Points

`meson_osd_afbcd.c` uses RDMA on G12A so MAFBC configuration swaps are replayed synchronously on VSYNC. Shared state lives in `priv->rdma` and `priv->io_base`.

## Risks

The descriptor capacity check compares `offset` against `SZ_4K / RDMA_DESC_SIZE`, but `offset` is a u32-array index incremented twice per descriptor; this effectively halves intended capacity and should be reviewed. Overflow only emits `dev_warn_once`, so later writes are silently dropped. Only channel 1 is handled, and RDMA IRQs are not processed. `meson_rdma_flush()` computes an end address using `(offset * RDMA_DESC_SIZE) - 1`; flushing with zero descriptors would underflow.

## Test/Build Signals

Build requires DMA mapping and Meson register definitions. Runtime validation should include allocation/free, repeated setup/flush cycles, VSYNC-triggered register replay, AFBC configuration swaps without tearing, and overflow behavior under large batches.
