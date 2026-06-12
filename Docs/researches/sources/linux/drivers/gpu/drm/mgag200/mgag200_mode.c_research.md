# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_mode.c

## Purpose
`mgag200_mode.c` implements shared KMS mode-setting for the mgag200 driver. It handles gamma LUT programming, VGA CRTC timing registers, framebuffer format and pitch/start-address registers, display enable/disable, shadow-buffer damage copies into VRAM, primary-plane helpers, CRTC atomic helpers/state, global mode validation, and DRM mode-config initialization.

## Important APIs/Data Structures
- Public CRTC/plane helpers include `mgag200_primary_plane_helper_*`, `mgag200_crtc_helper_*`, `mgag200_crtc_reset()`, duplicate/destroy state, `mgag200_set_mode_regs()`, `mgag200_set_format_regs()`, `mgag200_enable_display()`, `mgag200_init_registers()`, and `mgag200_mode_config_init()`.
- Public format arrays expose XRGB8888, RGB565, and RGB888 with linear modifiers.
- `struct mgag200_crtc_state` carries the selected format, precomputed PLL values, and BMC video-reset flag.
- Static helpers program gamma, wait for vsync/busy, calculate mode bandwidth, calculate framebuffer offset, and copy damage.

## Control Flow
Plane atomic check validates no scaling and marks the CRTC mode changed when framebuffer format changes. Plane update copies damaged shadow regions into VRAM, sets scanout start address to zero, and programs offset/pitch. CRTC atomic check validates primary-plane presence, delegates PLL calculation to the variant, and validates gamma LUT size. CRTC enable writes format and timing registers, calls the variant PLL update, loads gamma, and enables display; disable blanks sync. Mode-config validation checks VRAM size and optional per-device bandwidth limits.

## Dependencies
The file depends on DRM atomic, color-management, damage, EDID, framebuffer, GEM shadow, panic scanout, and print helpers. It uses register macros and variant contracts from `mgag200_drv.h`. It assumes shadow-buffer GEM operation because the hardware scanout is populated by CPU copies into MMIO VRAM.

## Integration Points
All variant pipeline initializers attach these helpers via macro bundles. Variant PLL callbacks are invoked through `mdev->funcs`. VGA/BMC output setup provides connectors for the CRTC. `mgag200_drv.c` and variant constructors call `mgag200_mode_config_init()`.

## Risks
- Register timing programming is legacy VGA-style bit packing; off-by-one or alignment changes can break modes.
- Horizontal timings must be divisible by 8 and dimensions are capped by hardware limits.
- Damage copying assumes linear shadow framebuffers and VRAM offset zero.
- Busy-wait display enable/disable paths are TODOs and may stall.
- Gamma support depends on the current framebuffer format stored in extended CRTC state.

## Test/Build Signals
Build signals include all DRM helper APIs and format arrays resolving. Runtime signals include successful atomic modesets, format changes, fbdev scanout, gamma updates, damage clipping, VRAM capacity rejection, and mode rejection for illegal timing/bandwidth.
