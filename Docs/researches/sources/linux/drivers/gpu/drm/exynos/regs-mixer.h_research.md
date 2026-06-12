# Research: sources/linux/drivers/gpu/drm/exynos/regs-mixer.h

## Purpose
`regs-mixer.h` defines register offsets and bitfields for the Samsung Exynos HDMI mixer block, including global status/configuration, interrupt control, layer priority, video blending, graphic layer registers, background colors, color matrix coefficients, resolution, and shadow registers.

## Important APIs and Data Structures
- Parameterized macros such as `MXR_GRAPHIC_CFG(i)`, `MXR_GRAPHIC_BASE(i)`, `MXR_GRAPHIC_SPAN(i)`, `MXR_GRAPHIC_WH(i)`, and `MXR_GRAPHIC_DXY(i)` address graphic windows.
- `MXR_MASK()` and `MXR_MASK_VAL()` pack fields into mixer register bit ranges.
- Bitfield macros configure reset/run/sync, output destination, RGB/YUV mode, quantization range, scan mode, layer enables, graphics format, scaling flags, alpha/blending, vblank interrupts, and layer priorities.

## Control Flow
No code executes here. `exynos_mixer.c` uses these definitions while enabling/disabling the mixer, programming graphic planes, setting RGB conversion mode, handling vblank interrupts, and synchronizing shadow updates.

## Dependencies
The header depends on mixer driver code for MMIO access and validation. It is paired with `regs-vp.h` when the SoC includes a video processor window.

## Integration Points
The macros map Exynos DRM CRTC and plane state into mixer register programming. Graphic plane format, source/destination geometry, framebuffer DMA base, z-order, alpha, and vblank event handling all flow through this register interface.

## Risks
`MXR_MASK()` relies on shift arithmetic and must not be called with invalid bit ranges. The same register fields have different behavior across mixer versions, so driver version checks must gate usage. Shadow register comparison macros must stay aligned with real hardware layout for sync detection.

## Test and Build Signals
Build coverage is through `exynos_mixer.c`. Runtime signals include successful mixer reset/run, vblank interrupt handling, graphic plane scanout, alpha/premultiplied blending, layer priority, RGB range/colorimetry output, and shadow sync behavior.
