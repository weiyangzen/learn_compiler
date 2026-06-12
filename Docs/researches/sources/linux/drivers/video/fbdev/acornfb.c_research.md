# Research: sources/linux/drivers/video/fbdev/acornfb.c

## Purpose
`acornfb.c` implements the framebuffer driver for Acorn VIDC 1/1a/20 graphics hardware. It registers a platform driver named `acornfb`, chooses a monitor-safe default mode, allocates or uses video memory, programs VIDC timing and palette registers, and exposes fbdev operations for mode validation, mode setting, color registers, and panning.

## Important APIs/Data Structures
The central globals are `fb_info`, `current_par`, and `current_vidc`. `current_par` is a `struct acornfb_par` from `acornfb.h` and tracks VRAM/DRAM choice, palette state, monitor type, DPMS, and screen end. `monspecs[]` maps RISC OS monitor types to horizontal and vertical frequency ranges. `modedb[]` and `acornfb_default_mode` provide mode candidates. `acornfb_ops` supplies `FB_DEFAULT_IOMEM_OPS`, `fb_check_var`, `fb_set_par`, `fb_setcolreg`, and `fb_pan_display`.

## Control Flow
`module_init(acornfb_init)` registers the platform driver. `acornfb_probe()` reads boot options with `fb_get_options("acornfb")`, initializes fb info, detects or parses monitor type, chooses a default mode via `fb_find_mode()`, determines VRAM versus DMA-allocated DRAM, calls `fb_set_var()`, and finally registers the framebuffer. Mode validation flows through `acornfb_check_var()`, which normalizes color bitfields, checks pixel-rate validity, adjusts timing and virtual height, then validates monitor frequencies. `acornfb_set_par()` sets visual and palette size, configures DMA start/end/control registers, updates DMA offset, and calls `acornfb_set_timing()`. Panning updates only the DMA start offset after bounds checks.

## Dependencies
The driver depends on ARM Acorn platform headers, machine hardware definitions, DMA allocation, and memory-mapped I/O helpers. VIDC20 paths use IOMD registers, `vidc_writel()`, `iomd_writel()`, and platform helpers such as `acornfb_default_control()`, `acornfb_default_econtrol()`, `acornfb_valid_pixrate()`, and `acornfb_vidc20_find_rates()`. Kconfig makes it built-in only with `FB_ACORN` on `ARM && ARCH_ACORN` and selects `FB_IOMEM_HELPERS`.

## Integration Points
The fbdev core calls `acornfb_ops` for validation, palette changes, panning, and memory access. Platform setup provides `vram_size` and platform device creation. The driver integrates with Acorn memory controllers through `MEMC` or `IOMD` conditional code. Users can influence monitor type, monitor frequency ranges, DPMS, and DRAM sizing through `acornfb` boot options parsed by `acornfb_setup()`.

## Risks
The file has architecture-specific assumptions and several compile-time paths, so coverage outside real Acorn hardware is limited. Video timing adjustment mutates user-provided modes to meet VIDC alignment rules, which can surprise callers if validation behavior changes. DRAM allocation failures abort probe, while VRAM sizing and screen-end calculations affect DMA bounds. Palette handling for 16 bpp expands a 32-entry logical palette into 256 VIDC entries and is easy to regress.

## Test/Build Signals
Build signal is a successful `CONFIG_FB_ACORN=y` Acorn ARM build. Probe success logs selected RAM type, VIDC name, resolution, hsync/vsync, and monitor range. Runtime signals include successful `register_framebuffer()`, `fbset` mode validation, palette changes in 1/2/4/8/16/32 bpp modes where supported, and correct ypan/ywrap behavior without DMA overruns.
