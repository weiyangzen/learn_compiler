# Research: sources/linux/drivers/video/fbdev/q40fb.c

## Purpose
`q40fb.c` is a minimal fbdev driver for the Q40 m68k machine framebuffer. It exposes a fixed 1024x512 16-bit truecolor framebuffer at a known physical screen address and registers it through a synthetic platform device/driver pair.

## Important APIs/Data Structures
- `q40fb_fix` defines fixed framebuffer properties: id `Q40`, 1 MiB memory, packed pixels, truecolor visual, 2048-byte line length, and no acceleration.
- `q40fb_var` defines fixed mode properties: 1024x512, 16 bpp, Q40-specific RGB bitfields, physical dimensions, and noninterlaced activation.
- `q40fb_setcolreg()` builds the 16-entry pseudo-palette for truecolor modes and rejects register numbers above 255.
- `q40fb_ops` uses default IOMEM fb operations plus `.fb_setcolreg`.
- `q40fb_driver` and `q40fb_device` form the platform binding used by module init.

## Control Flow
- `q40fb_init()` honors `fb_get_options("q40fb", NULL)`, registers the platform driver, then registers the platform device and unwinds the driver if device registration fails.
- `q40fb_probe()` rejects non-Q40 machines with `-ENXIO`, sets `smem_start` to `Q40_PHYS_SCREEN_ADDR`, allocates fb_info with space for a 16-entry pseudo-palette, fills fixed/variable/op fields, points `screen_base` at the already-mapped physical address, allocates a 256-entry cmap, writes display control register value `3`, registers the framebuffer, and logs success.
- There is no remove path; lifetime is effectively module/platform lifetime after init.

## Dependencies
- Linux fbdev core, platform device APIs, module init, default IOMEM fb helpers, and cmap allocation.
- m68k/Q40 architecture definitions: `MACH_IS_Q40`, `master_outb()`, and `DISPLAY_CONTROL_REG`.
- Assumes Q40 framebuffer memory is already mapped by architecture setup.

## Integration Points
- Registers a platform driver and device both named `q40fb`.
- Integrates with fbdev/fbcon through `register_framebuffer()`.
- Uses Q40 master I/O to enable/configure display control.

## Risks
- `screen_base` is assigned from a physical constant cast to a pointer, relying on architecture pre-mapping.
- No explicit cleanup/remove/module_exit path is present in this file.
- Mode, memory size, and format are fixed; no validation callbacks are provided for user-requested modes.
- Pseudo-palette encoding uses Q40-specific RGB bit offsets and should be checked against hardware expectations.

## Test/Build Signals
- Build requires m68k/Q40 architecture headers and fbdev IOMEM helpers.
- Probe should return `-ENXIO` on non-Q40 and register exactly one framebuffer on Q40.
- Runtime checks are simple: display-control write, framebuffer registration, pseudo-palette updates for regno < 16, and failure cleanup for cmap/register errors.
