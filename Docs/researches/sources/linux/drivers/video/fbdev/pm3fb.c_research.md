# Research: sources/linux/drivers/video/fbdev/pm3fb.c

## Purpose
`pm3fb.c` is a PCI fbdev driver for 3Dlabs Permedia3 hardware. It maps MMIO and framebuffer memory, sizes VRAM, validates and programs video modes, initializes the 2D engine, provides accelerated drawing and hardware cursor support, handles palette/blanking/panning, and registers an fbdev device.

## Important APIs/Data Structures
- Options include `mode_option`/`mode`, `noaccel`, `hwcursor`, and `nomtrr`.
- `struct pm3_par` stores mapped registers, current video-control value, screen base in hardware units, pseudo palette, and write-combine cookie.
- `pm3fb_fix` defines default fixed info for a Permedia3 packed-pixel framebuffer.
- Low-level helpers `PM3_READ_REG()`, `PM3_WRITE_REG()`, `PM3_WAIT()`, and `PM3_WRITE_DAC_REG()` serialize register and DAC access.
- `pm3fb_ops` provides mode validation/programming, color map, panning, acceleration, blanking, sync, cursor, mmap, and default I/O-memory read/write helpers.
- `pm3fb_size_memory()` probes available framebuffer memory by writing test patterns across a temporary full aperture mapping.

## Control Flow
- Init rejects disabled fb modesetting, parses built-in options when applicable, and registers a PCI driver for 3Dlabs device ID `0x0a`.
- Probe removes aperture conflicts, enables PCI, allocates `fb_info`, maps the register BAR, temporarily probes framebuffer memory size, maps the real framebuffer write-combined, optionally enables write combining, initializes fbdev ops/fix/palette/acceleration flags/pixmap, finds the initial mode, validates it, allocates cmap, registers fbdev, and stores PCI driver data.
- `pm3fb_check_var()` normalizes bpp bitfields, enforces BGRA order for direct modes, rejects virtual-x mismatch, x offset, interlace, out-of-range geometry, insufficient memory, and too-fast pixel clocks.
- `pm3fb_set_par()` calculates screen base and video-control flags, updates fixed visual/line length, clears hardware colormap, disables hardware cursor, initializes the 2D engine, and writes video timing/RAMDAC mode registers.
- `pm3fb_init_engine()` resets 2D/render state, read/write buffer setup, pixel size, dither mode, framebuffer size, masks, and local-buffer disablement before syncing.
- Accelerated fill/copy/image operations clip to virtual bounds and program PM3 2D registers; fallback cfb helpers are used when acceleration is disabled or image depth is unsupported.
- Remove unregisters fbdev, frees cmap/pixmap, removes write combining, unmaps/releases framebuffer and MMIO resources, and releases `fb_info`.

## Dependencies
- PCI, aperture conflict removal, fbdev, module parameter, memory mapping, delay, and write-combine APIs.
- Permedia3 hardware definitions from `<video/pm3fb.h>`.
- Generic fbdev mode database and cfb fallback routines.

## Integration Points
- PCI driver name is `pm3fb`, with module device table for 3Dlabs hardware.
- fbdev userspace interacts through mode setting, mmap, pan, blank, cmap, cursor, and drawing hooks.
- The driver uses `FBINFO_HWACCEL_XPAN`, `YPAN`, `COPYAREA`, `IMAGEBLIT`, and `FILLRECT` flags unless `noaccel` is selected.

## Risks
- `pm3fb_size_memory()` writes test patterns across the framebuffer aperture; this is invasive and assumes hardware can tolerate probing before full mode setup.
- Probe allocates PCI resources but does not call `pci_disable_device()` on all failure/remove paths, unlike some sibling drivers.
- Mode validation supports only 8, 16, and 32 bpp paths; unsupported bpp can still flow into some default cases if callers bypass validation.
- Acceleration code depends on precise FIFO waits and register ordering; missing waits or unsupported bpp can corrupt rendering.
- Global `pm3fb_fix` is mutable and shared across devices, limiting safe multi-card behavior.

## Test/Build Signals
- Build requires `CONFIG_PCI`, `<video/pm3fb.h>`, and fbdev cfb helpers.
- Runtime probe should report a Permedia3 framebuffer and detect nonzero memory size.
- Tests should cover initial mode selection, 8/16/32 bpp modes, panning, blanking levels, cmap updates, cursor shape/color/position, acceleration enabled/disabled, mmap, and memory-size detection on target boards.
