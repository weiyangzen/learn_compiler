# Research: sources/linux/drivers/video/fbdev/platinumfb.c

## Purpose
`platinumfb.c` drives the Apple PowerMac "platinum" onboard framebuffer. It discovers Open Firmware resources, maps display registers, framebuffer memory, and DACula colormap registers, probes VRAM size and DAC type, chooses a Mac video/color mode, programs timing hardware, and registers an fbdev device.

## Important APIs/Data Structures
- `struct fb_info_platinum` stores fbdev pointer, selected Mac video/color mode, geometry, cached palette, pseudo palette, mapped colormap/platinum registers, framebuffer mapping, VRAM size, DAC/clock type, and resource descriptors.
- `platinumfb_ops` provides default I/O-memory fbdev operations plus `fb_check_var`, `fb_set_par`, `fb_setcolreg`, and `fb_blank`.
- `platinum_var_to_par()` converts fbdev var settings to Mac `vmode`/`cmode`, validates table support and VRAM requirements, and updates driver state.
- `platinum_set_hardware()` programs the Platinum timing registers and DACula controls using tables from `platinumfb.h`.
- `set_platinum_clock()` writes DACula clock parameters based on DAC type and the selected mode.
- Boot/module options parsed by `platinumfb_setup()` allow `vmode:<n>` and `cmode:<depth>`.

## Control Flow
- Init parses `video=platinumfb:` options in built-in configurations and registers an OF platform driver matching `platinum`.
- Probe allocates `fb_info`, reads register/framebuffer resources, requests framebuffer memory, maps up to 4 MiB of framebuffer, maps the Platinum registers, maps the fixed colormap register address, detects installed VRAM banks by writing sentinel bytes, reads DACula type to choose clock table, stores driver data, and calls `platinum_init_fb()`.
- `platinum_init_fb()` reads monitor sense, uses NVRAM defaults when available, falls back through monitor-sense mapping and 640x480x8, reduces color depth to fit VRAM, initializes fb metadata, applies the default mode with `fb_set_var()`, and registers the framebuffer.
- `fb_set_par` validates/converts `info->var`, programs hardware, adjusts `screen_base`, `smem_start`, visual type, and line length according to selected mode and framebuffer offset.
- `fb_setcolreg` writes 8-bit DAC entries and updates the pseudo palette for 16- or 32-bit direct color modes.
- Remove unregisters fbdev, unmaps framebuffer/register/cmap mappings, releases reserved regions, and frees `fb_info`.

## Dependencies
- Linux fbdev, OF address, platform device, nvram, mm, delay, and module APIs.
- Local `macmodes.h` for Mac mode conversion and monitor-sense mapping.
- Local `platinumfb.h` for register layouts, timing tables, pitch/offset/mode arrays, and mode attributes.
- PowerPC cache invalidation is used when available while probing VRAM.

## Integration Points
- Matches OF nodes named `platinum`.
- Uses Mac NVRAM bytes `NV_VMODE` and `NV_CMODE` when `CONFIG_NVRAM` is reachable.
- fbdev mode changes flow through generic `fb_set_var()` into `platinumfb_check_var()` and `platinumfb_set_par()`.
- The colormap device is hard-coded at physical address `0xf301b000`, outside the OF resources used for main registers and framebuffer.

## Risks
- Register space is intentionally not requested because it may overlap the northbridge; this avoids false conflicts but weakens resource ownership.
- The colormap physical address is hard-coded with a comment noting it may not come from firmware.
- VRAM probing writes directly to mapped framebuffer banks and relies on cache invalidation semantics.
- Error handling in probe after `platinum_init_fb()` failure unmaps mappings but does not release all previously requested regions in that failure branch.
- `platinumfb_blank()` is effectively a stub, so fbdev blanking does not power down or blank hardware.
- `fb_set_par` prints line length with `printk()` on every mode set, which may be noisy.

## Test/Build Signals
- Build requires PowerMac/OF framebuffer support plus `macmodes.h` and `platinumfb.h`.
- Runtime signals include logs for detected hardware, monitor sense, VRAM bank pattern, DACula type, selected video/color mode, and successful framebuffer registration.
- Functional checks should cover NVRAM/default-mode fallback, `vmode`/`cmode` boot options, insufficient-VRAM color-depth reduction, palette writes, and mode changes through fbdev.
