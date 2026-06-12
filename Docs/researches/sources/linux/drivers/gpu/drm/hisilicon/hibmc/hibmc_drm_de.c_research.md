# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_de.c

## Purpose
- Implements hibmc display-engine KMS objects: primary plane, CRTC, mode programming, PLL setup, vblank control, gamma LUT, and display power transitions.
- Bridges DRM atomic state into hibmc CRT controller and framebuffer registers.

## Important APIs/Data Structures
- `struct hibmc_display_panel_pll` and `struct hibmc_dislay_pll_config` model PLL fields and the supported resolution-to-PLL lookup table.
- `hibmc_pll_table[]` lists supported 60 Hz-ish modes up to 1920x1200 with precomputed PLL register values.
- Plane callbacks validate no-scaling/no-negative-origin/128-byte pitch rules and program framebuffer address, width, stride, and pixel format.
- CRTC callbacks handle DPMS, atomic enable/disable/begin/flush, mode validation, mode programming, vblank enable/disable, and gamma loading.
- Public `hibmc_de_init()` creates the primary plane, CRTC, gamma table, and helper hooks.

## Control Flow
- Plane atomic check rejects scaling, negative positions, out-of-mode bounds, and unaligned pitch; atomic update writes the pinned VRAM offset and format registers.
- CRTC enable powers mode 0, opens display/localmem gates, enables vblank, and turns DPMS on; disable reverses DPMS/vblank and gates the hardware.
- Mode setting writes CRT PLL control, horizontal/vertical totals and syncs, selects PLL values from `hibmc_pll_table`, programs auto-centering, and commits display control bits.
- Atomic flush sends a pending page-flip event under the DRM event lock.
- Gamma set writes the hardware palette and enables gamma in display control.

## Dependencies
- Depends on DRM atomic helpers, GEM VRAM helpers, vblank support, and register definitions from `hibmc_drm_regs.h`.
- Calls power/gate helpers implemented in `hibmc_drm_drv.c`.

## Integration Points
- Initialized from `hibmc_kms_init()` before DP/VGA connectors attach to the CRTC.
- Supplies the primary plane and CRTC used by both DP and VDAC encoders.
- Interacts with the PCI interrupt handler through vblank enable/status registers.

## Risks
- Mode support is table-driven and limited; unsupported resolutions are rejected even if the hardware might otherwise scan them out.
- PLL programming sequence uses fixed delays and precomputed magic values, so timing regressions are hardware-visible.
- Pixel-format encoding is derived from bytes-per-pixel and only supports the formats listed in `channel_formats1`.
- Plane update assumes BOs are pinned by the GEM VRAM plane helper before programming the scanout address.

## Test/Build Signals
- Build success verifies DRM atomic/GEM VRAM callback signatures.
- Runtime signals include mode-valid decisions, stride validation failures, vblank event delivery, page flips, gamma updates, and scanout on each table-supported resolution.
