# Research: sources/linux/drivers/video/fbdev/aty/mach64_accel.c

## Purpose

`mach64_accel.c` implements Mach64 2D acceleration support for atyfb. It initializes the GUI engine, resets engine error state, and provides accelerated fbdev `copyarea`, `fillrect`, and `imageblit` callbacks with software fallbacks when acceleration is disabled or unsupported for a specific blit shape.

## Important APIs and Data Structures

- `aty_reset_engine(struct atyfb_par *par)` disables/enables the GUI engine and acknowledges host/FIFO errors.
- `aty_init_engine(struct atyfb_par *par, struct fb_info *info)` programs the standard 2D engine context: pitch, destination/source registers, scissors, colors, masks, mix, pixel width, chain mask, and optional 3D reset.
- `atyfb_copyarea()`, `atyfb_fillrect()`, and `atyfb_imageblit()` are fbdev drawing callbacks used by the base driver's `fb_ops`.
- `rotation24bpp()` computes Mach64 24-bpp rotation control because 24-bpp acceleration is performed through an 8-bpp engine view.
- `draw_rect()` writes `DST_Y_X` and `DST_HEIGHT_WIDTH` and marks the blitter busy.
- The file declares a `BM_DESCRIPTOR_ENTRY` type and DMA descriptor constants, but the DMA path is only noted as work in progress and not used in the visible control flow.

## Control Flow

- Engine initialization starts with framebuffer geometry, derives pitch and virtual width, triples horizontal units in 24-bpp modes, optionally resets the Rage Pro 3D engine, resets the GUI engine, initializes VGA page selectors, and writes a known engine context.
- `atyfb_copyarea()` exits if the chip is asleep, the rectangle is empty, or acceleration is disabled. Otherwise it adjusts coordinates for 24-bpp, chooses reverse directions for overlapping copies, applies 24-bpp rotation when needed, sets source blit registers, and emits the destination rectangle.
- `atyfb_fillrect()` exits under the same sleep/empty/noaccel checks, resolves the color through the pseudo-palette for true/direct color, adjusts 24-bpp coordinates, configures foreground solid fill state, and draws the rectangle.
- `atyfb_imageblit()` falls back to `cfb_imageblit()` unless acceleration is enabled and the image depth is either monochrome or matches the framebuffer depth. It programs host pixel width by image depth, handles 24-bpp destination rotation/triple-host behavior, loads foreground/background colors for monochrome images, computes source byte counts, programs mix/source state, writes image bytes through the host data path, and marks the blitter busy.

## Dependencies

- Uses fbdev drawing types and generic software fallbacks: `cfb_copyarea`, `cfb_fillrect`, and `cfb_imageblit`.
- Uses Mach64 register definitions and helper functions/macros such as `aty_st_le32()`, `aty_ld_le32()`, `wait_for_fifo()`, `wait_for_idle()`, and feature checks through `M64_HAS()`.
- Depends on `struct atyfb_par` fields including `asleep`, `accel_flags`, `crtc`, `blitter_may_be_busy`, and framebuffer color state reachable through `fb_info`.

## Integration Points

- The base driver installs these callbacks into `atyfb_ops` and calls `aty_init_engine()` from mode setting when text acceleration is enabled.
- `atyfb_base.c` checks `par->blitter_may_be_busy` and waits for idle before sensitive operations such as mode programming, release, suspend, and sync.
- Cursor support and CRTC programming share engine enable/disable bits through Mach64 registers, so reset and initialization must preserve expected cursor/display state.

## Risks

- 24-bpp support is fragile because horizontal coordinates, widths, and rotation are translated into an 8-bpp engine model.
- The accelerated functions assume callers provide clipped rectangles; unlike the Radeon acceleration file, these routines do not visibly clip against virtual resolution in this file.
- Host-data image blits depend on correct byte count, alignment, and pixel-width state; unsupported image depths fall back, but edge cases in 24-bpp mono images still rely on hardware-specific triple-host behavior.
- `par->blitter_may_be_busy` is the main local signal for later synchronization; missing updates could allow mode changes or release paths to race active blits.

## Test and Build Signals

- Build requires Mach64 fbdev acceleration support and the register/helper definitions from the ATI fbdev headers.
- Functional smoke tests include accelerated console scrolling, rectangle clears, overlapping copy regions in all directions, 8/15/16/24/32-bpp fill/copy modes, and monochrome glyph rendering.
- Regression tests should compare output with `noaccel` software fallback, especially for 24-bpp and overlapping copy areas.
- Suspend/resume and mode-switch tests should verify `aty_init_engine()` restores usable acceleration after CRTC/PLL changes.
