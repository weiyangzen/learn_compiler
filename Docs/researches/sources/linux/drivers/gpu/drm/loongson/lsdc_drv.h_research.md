# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_drv.h

## Purpose
Central Loongson driver header defining chip descriptors, display pipe composition, CRTC/plane/output wrappers, KMS callback tables, GEM tracking state, device state, conversion helpers, and MMIO accessors.

## Important APIs/Data Structures
Important structures include `struct lsdc_desc`, `struct loongson_gfx_desc`, `struct lsdc_crtc_hw_ops`, `struct lsdc_crtc`, `struct lsdc_primary`, `struct lsdc_cursor`, `struct lsdc_output`, `struct lsdc_display_pipe`, `struct lsdc_kms_funcs`, `struct lsdc_crtc_state`, `struct lsdc_gem`, and `struct lsdc_device`.

## Control Flow
Inline control flow provides container conversions and register helpers such as `lsdc_rreg32()`, `lsdc_wreg32()`, `lsdc_ureg32_set()`, `lsdc_ureg32_clr()`, and per-pipe register accessors. The rest is data contracts and prototypes.

## Dependencies
Depends on PCI, DRM core object headers, TTM device, local I2C, IRQ, GFX PLL, output, pixel PLL, and register headers.

## Integration Points
Included by almost every Loongson source file. It defines how two fixed display pipes are assembled from CRTC, primary plane, cursor plane, output, and I2C channel.

## Risks
Because it is central, field changes have wide impact. Register helper callers must handle locking where needed; only I2C code uses `reglock` explicitly. The `to_loongson_gfx()` conversion assumes the descriptor is embedded in `struct loongson_gfx_desc`.

## Test/Build Signals
Compile-time signal is all Loongson objects agreeing on common state. Runtime signal is `struct lsdc_device` carrying valid descriptor, MMIO base, VRAM/GTT ranges, and pipe objects after probe.
