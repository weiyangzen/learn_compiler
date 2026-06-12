# Research: sources/linux/drivers/video/fbdev/clps711x-fb.c

## Purpose
This file provides a platform fbdev driver for Cirrus Logic CLPS711X/EP7209 LCD controllers. It maps LCD control registers and framebuffer memory, derives hardware LCD timing from devicetree display timing, controls LCD enable through a syscon register, and exposes low-depth grayscale framebuffer modes.

## Important APIs and Data Structures
`struct clps711x_fb_info` stores the clock, register base, syscon regmap, framebuffer size, native mode, optional LCD regulator, AC prescale, and colormap inversion flag. The fb operations are `clps711x_fb_ops`, combining `FB_DEFAULT_IOMEM_OPS` with `fb_setcolreg`, `fb_check_var`, `fb_set_par`, and `fb_blank`. LCD power integration is through `struct lcd_ops clps711x_lcd_ops`.

## Control Flow
Probe exits early when `fb_get_options(CLPS711X_FB_NAME, NULL)` disables the device. It allocates `fb_info`, maps control and framebuffer resources, verifies the framebuffer physical alignment required by `FBADDR`, obtains the clock and syscon, parses a `display` phandle for mode/bpp/ac-prescale/cmap inversion, optionally disables a mismatched active LCD, clears memory for a fresh setup, creates an LCD class device, calls `fb_set_var()`, and registers the framebuffer.

## Dependencies
The driver depends on platform resources, devicetree display timing helpers, regmap/syscon for `SYSCON1_LCDEN`, common clock APIs, optional regulator APIs, LCD class support, fbdev cmap helpers, and generic I/O-memory fb operations.

## Integration Points
The driver registers as a platform driver matching `cirrus,ep7209-fb`. It interacts with fbdev through `register_framebuffer()`, with the LCD subsystem through `devm_lcd_device_register()`, and with board power control through the optional `lcd` regulator.

## Risks
Only 1 to 4 bpp modes are valid, and LCDCON field ranges constrain x/y geometry. The code requires framebuffer physical alignment to 256 MiB and assumes the programmed base can be represented by the high nibble. A missing display phandle, bad bpp, clock-derived pixel prescale underflow, or syscon failure prevents probe.

## Test and Build Signals
Build coverage requires fbdev, platform, OF display timing, regmap/syscon, clock, regulator, and LCD class support. Runtime signals include correct parsing of native timing, successful low-bpp colormap writes to `PALLSW`/`PALMSW`, LCD enable toggling around `set_par`, and clean remove disabling `SYSCON1_LCDEN`.
