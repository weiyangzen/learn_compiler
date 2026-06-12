# Research: sources/linux/drivers/gpu/drm/meson/meson_rdma.h

## Purpose

This header declares the Meson VPU register-DMA helper API used for synchronized register programming.

## Important APIs/Data Structures

- `meson_rdma_init()` and `meson_rdma_free()` manage the coherent descriptor buffer and RDMA hardware lifetime.
- `meson_rdma_setup()` configures channel 1 access mode.
- `meson_rdma_reset()` and `meson_rdma_stop()` stop channel activity and reset software state.
- `meson_rdma_writel_sync()` records and immediately writes a register update.
- `meson_rdma_flush()` arms channel 1 to replay recorded writes on VSYNC.

No RDMA structure is exposed here; storage is in `struct meson_drm`.

## Control Flow

Typical use is initialize, setup, queue one or more `writel_sync` calls, flush, then eventually stop/free. Reset can be used between batches or before disabling the user of RDMA.

## Dependencies

The header includes `meson_drv.h`, which supplies `struct meson_drm` and the embedded RDMA state. Consumers need Meson register constants for the `reg` arguments passed to `meson_rdma_writel_sync()`.

## Integration Points

The main in-scope user is the G12A AFBC decoder setup path in `meson_osd_afbcd.c`. The API abstracts RDMA register details while still using logical Meson register offsets from `meson_registers.h`.

## Risks

The API does not report queue overflow from `meson_rdma_writel_sync()` and `flush()` has no return value, so callers cannot recover from descriptor truncation. It is single-channel and single-buffer by design; concurrent users would need higher-level serialization.

## Test/Build Signals

Compile-time signals are prototype visibility and `struct meson_drm` definition. Runtime signals include successful RDMA buffer allocation, synchronized register replay on VSYNC, and clean free without active channel use.
