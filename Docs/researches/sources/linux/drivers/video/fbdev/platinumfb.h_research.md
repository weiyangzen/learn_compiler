# Research: sources/linux/drivers/video/fbdev/platinumfb.h

## Purpose
`platinumfb.h` supplies the hardware register layouts and static timing tables used by `platinumfb.c` to program Apple Platinum display modes. Despite the header-style name, it contains data definitions for all supported Mac video modes.

## Important APIs/Data Structures
- `struct cmap_regs` models DACula colormap registers with padded 16-byte spacing for address/data/lut access.
- `struct preg` and `struct platinum_regs` model 128 padded 32-bit Platinum hardware registers.
- `struct platinum_regvals` describes one mode's framebuffer offset, per-color-mode pitch, 26 timing registers, offset/mode/DACula control bytes, and two clock parameter pairs.
- `platinum_reg_init_1` through `platinum_reg_init_20` encode mode-specific timing data for 512x384 through 1280x1024 modes.
- `platinum_reg_init[VMODE_MAX]` maps Mac mode numbers to the corresponding table entries.
- `struct vmode_attr` and `vmode_attrs[VMODE_MAX]` provide resolution, refresh, and interlace metadata.
- `DIV2`, `DIV4`, `DIV8`, and `DIV16` encode clock divider bits used in clock parameter tables.

## Control Flow
- There is no executable control flow in this file beyond static initializers. `platinumfb.c` indexes `platinum_reg_init[pinfo->vmode - 1]` to program registers and `vmode_attrs[pinfo->vmode - 1]` to calculate resolution, pitch, and memory requirements.

## Dependencies
- Requires `VMODE_MAX` and Mac video mode constants from `macmodes.h` before inclusion in `platinumfb.c`.
- The register layout assumes big-endian register access through `out_be32()` in the driver and 8-bit DAC access through `out_8()`/`in_8()`.

## Integration Points
- `platinum_set_hardware()` consumes `regs`, `offset`, `mode`, `dacula_ctrl`, `pitch`, and `fb_offset`.
- `set_platinum_clock()` consumes `clock_params` and DAC type to program clock registers.
- `platinum_vram_reqd()`, `platinum_var_to_par()`, and `platinumfb_set_par()` consume `vmode_attrs` and pitch/offset data.

## Risks
- The header defines non-`static const` global-looking data (`vmode_attrs`) and many `static` table objects; inclusion in more than one translation unit would duplicate or conflict with definitions.
- Timing data is literal hardware programming data with no runtime validation beyond array presence and VRAM fit.
- Some comments mark modes as copied or unsupported, so table correctness depends on hardware history rather than computed timings.
- Indexing is one-based mode number to zero-based array; callers must validate mode range before indexing.

## Test/Build Signals
- Build signals come from successful compilation of `platinumfb.c` with this header and `macmodes.h`.
- Runtime validation should exercise each supported `VMODE_*` table that target hardware can display, including 8-, 16-, and 32-bit color modes where VRAM permits.
- Mode tests should confirm framebuffer offsets, line lengths, and refresh timing align with monitor sense/NVRAM-selected modes.
