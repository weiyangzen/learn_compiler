# Research: sources/linux/drivers/gpu/drm/mxsfb/mxsfb_drv.h

## Purpose

This header defines the shared private interface for the older MXSFB/eLCDIF DRM driver. It connects platform-resource setup in `mxsfb_drv.c` with display object and register programming in `mxsfb_kms.c`.

## Important APIs/Data Structures

- `struct mxsfb_devdata` captures hardware-version differences: transfer-count/current-buffer/next-buffer offsets, HSYNC width mask and shift, overlay support, CTRL2 support, and CRC32 support.
- `struct mxsfb_drm_private` stores devdata, MMIO base, clocks, IRQ, DRM device, primary and overlay planes, CRTC, encoder, connector, bridge, and CRC state.
- `to_mxsfb_drm_private()` retrieves private data from `drm->dev_private`.
- `mxsfb_enable_axi_clk()` and `mxsfb_disable_axi_clk()` expose AXI clock control to KMS code.
- `mxsfb_kms_init()` is the KMS registration entry point.

## Control Flow

The private object is allocated during load, populated with resources and devdata, then passed to `mxsfb_kms_init()`. KMS callbacks later use the same object to program version-specific register offsets, toggle optional overlay behavior, and control CRC state.

## Dependencies

The header depends on DRM CRTC, device, encoder, and plane declarations and forward-declares `struct clk`. Register constants are intentionally kept in `mxsfb_regs.h`.

## Integration Points

The header is the local ABI between driver lifecycle code and KMS code. Device-tree match data fills `mxsfb_devdata`; KMS uses those flags to decide whether to create overlay and CRC-capable CRTC functions. The connector and bridge fields are populated during bridge attachment and consumed during atomic enable for bus format/flags selection.

## Risks

The private object uses embedded DRM objects, so lifetime must follow DRM cleanup order. Any new hardware version must provide consistent devdata offsets and feature flags or the KMS code will write wrong registers. The `crc_active` boolean is touched by CRTC callbacks and read in IRQ context, so behavioral changes should consider concurrency.

## Test/Build Signals

Compilation of both MXSFB C files validates the header contract. Runtime validation includes successful probe, correct per-compatible register programming, overlay creation only on supported hardware, CRC callbacks only when `has_crc32` is true, and clean suspend/remove paths.
