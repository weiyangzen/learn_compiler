# Research: sources/linux/drivers/gpu/drm/imx/lcdc/imx-lcdc.c

## Purpose
`imx-lcdc.c` implements a DRM simple-display-pipe driver for legacy i.MX LCDC hardware. It programs timing registers, framebuffer base/pitch/format, clocks, vblank IRQ handling, bridge connector setup, and DRM device registration.

## Important APIs/Data Structures
`struct imx_lcdc` embeds `struct drm_device`, `struct drm_simple_display_pipe`, connector pointer, MMIO base, and three clocks: `ipg`, `ahb`, and `per`. Supported framebuffer formats are `DRM_FORMAT_RGB565` and `DRM_FORMAT_XRGB8888`. Key functions are `imx_lcdc_get_format()`, `imx_lcdc_update_hw_registers()`, pipe enable/disable/check/update callbacks, `imx_lcdc_irq_handler()`, `imx_lcdc_probe()`, remove, and shutdown.

## Control Flow
Probe allocates the DRM device, maps registers, finds the downstream bridge, gets clocks, sets a 32-bit DMA mask, initializes mode config and simple display pipe, initializes vblank, attaches the bridge and bridge connector, toggles all LCDC clocks once to reset undefined bootloader state, sets mode limits, requests IRQ, registers the DRM device, and starts client setup. Pipe enable programs LPCR polarity/format/clock-divider state, disables hardware cursor, enables clocks, writes full timing/register state, and enables EOF vblank IRQ. Pipe update refreshes base address and, on format or CRTC changes, mode-sensitive registers; it arms or sends pending vblank events. Pipe disable disables clocks, sends any pending event, and masks vblank IRQ.

## Dependencies
The driver depends on DRM simple KMS helpers, DMA GEM helpers, bridge connector APIs, OF bridge discovery, Linux clock APIs, and platform MMIO/IRQ resources. It uses `FIELD_PREP()` heavily for register bitfields.

## Integration Points
The driver attaches to a downstream bridge from port 0 and exposes a bridge connector. Display bus flags from the connector influence LPCR data-enable and pixel-clock polarity. `drm_fb_dma_get_gem_addr()` maps DRM framebuffer state to the LCDC screen start address.

## Risks
The controller has no explicit enable bit, so clock sequencing doubles as start/stop and reset; wrong clock order can leave undefined hardware state. Mode check enforces 64-1024 dimensions and 16-pixel horizontal alignment. `imx_lcdc_update_hw_registers()` disables the PER clock for mode-sensitive writes when the old CRTC was enabled, so failures around clock state can affect register programming. Vblank IRQ status is read but not explicitly cleared in the visible code path, relying on hardware semantics.

## Test/Build Signals
Build requires `CONFIG_DRM_IMX_LCDC` and selected DRM helpers. Runtime signals include successful bridge connector creation, mode rejection outside LCDC limits, correct RGB565/XRGB8888 output, vblank events from EOF IRQ, no clock-enable errors, and clean shutdown through `drm_atomic_helper_shutdown()`.
