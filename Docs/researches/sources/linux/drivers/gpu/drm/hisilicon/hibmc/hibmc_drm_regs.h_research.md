# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_regs.h

## Purpose
- Defines the main hibmc display controller register map and bitfield helpers used by the PCI driver, display engine, VDAC, and I2C code.
- Captures power, gate, PLL, CRT timing, framebuffer, interrupt, palette, and panel-output constants.

## Important APIs/Data Structures
- Power and gate definitions cover `HIBMC_MISC_CTRL`, current/mode gates, power mode control, oscillator input, and local-memory reset.
- PLL definitions cover generic CRT/panel PLL fields plus precomputed `CRT_PLL1_HS_*` and `CRT_PLL2_HS_*` values for supported modes.
- CRT scanout definitions cover display control, DPMS, clock/sync polarity, timing enable, pixel format, framebuffer address/stride, horizontal/vertical total/sync, and palette base.
- VDAC/panel and interrupt definitions cover display output enable bits and raw vblank interrupt status/enable fields.
- `HIBMC_FIELD(field, value)` applies the matching mask to shifted field values.

## Control Flow
- The header has no runtime flow; its constants are consumed when probe configures power, CRTC mode setting programs timing/PLL, plane update programs scanout, and interrupts handle vblank.

## Dependencies
- Relies on include-side availability of integer types and bit macros.
- Encodes hardware-specific register ABI assumptions shared by multiple hibmc translation units.

## Integration Points
- Included by `hibmc_drm_drv.c`, `hibmc_drm_de.c`, and `hibmc_drm_vdac.c`.
- The PLL tables in `hibmc_drm_de.c` directly reference the precomputed PLL constants here.

## Risks
- Incorrect masks or offsets can silently misprogram display hardware, especially for PLL and timing fields.
- `HIBMC_FIELD()` requires every field macro to have a corresponding `_MASK` macro; new fields must preserve that convention.
- Some constants use mixed casing and literal values, so mechanical edits are easy to get wrong.

## Test/Build Signals
- Compile coverage checks symbol availability, but real validation requires mode setting, vblank interrupts, scanout format changes, and supported resolution PLL testing.
