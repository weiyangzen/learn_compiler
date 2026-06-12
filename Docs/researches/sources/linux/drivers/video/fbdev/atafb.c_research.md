# Research: sources/linux/drivers/video/fbdev/atafb.c

## Purpose

`atafb.c` is the core Atari framebuffer driver for built-in Atari display hardware and configured external framebuffer adapters. It owns driver registration, boot-option parsing, mode selection, framebuffer memory allocation/mapping, common `fb_ops`, Atari hardware abstraction through `struct fb_hwswitch`, and routing of drawing operations to depth-specific Atari blitters.

## Important APIs and Data Structures

- `struct atafb_par` stores the active Atari mode: `screen_base`, virtual height, `next_line`, and a hardware-specific union for TT, ST/E, Falcon, or external modes.
- `struct fb_hwswitch` is the local hardware backend interface. Backends provide `detect`, `encode_fix`, `decode_var`, `encode_var`, `get_par`, `set_par`, optional `blank`, `set_screen_base`, and `pan_display`.
- `atafb_ops` exposes fbdev callbacks: `fb_check_var`, `fb_set_par`, `fb_blank`, `fb_pan_display`, `fb_fillrect`, `fb_copyarea`, `fb_imageblit`, `fb_ioctl`, and default mmap/read/write helpers.
- `atafb_predefined`, `atafb_modedb`, and mode-name arrays define Atari built-in, Falcon, VGA-like, and user modes used by boot options and `fb_find_mode`.
- Global hardware state includes `fbhw`, `fb_info`, `current_par`, `screen_base`, `phys_screen_base`, `screen_len`, monitor flags, overscan settings, and external adapter parameters.

## Control Flow

Initialization starts in `atafb_init()`, which exits unless `MACH_IS_ATARI`, registers a platform device, and probes through `atafb_probe()`. Probe parses `atafb` options, selects the active hardware switch in priority order external, TT, Falcon, ST/E, installs the backend color-register callback, detects the current mode, validates a default mode, allocates Atari ST-RAM or maps external memory, initializes `fb_info`, sets the chosen mode, allocates a cmap, and registers the framebuffer.

Mode validation is layered. Public `atafb_check_var()` delegates to `fbhw->decode_var()` and then re-encodes the adjusted mode. `atafb_set_par()` decodes `info->var`, refreshes `info->fix`, and calls `ata_set_par()`, which calls the selected hardware backend and caches `current_par`. `atafb_get_var()` and `atafb_get_fix()` similarly go through backend encode functions.

Drawing callbacks clip against the virtual screen and dispatch by `bits_per_pixel`: 1 bpp uses `atafb_mfb_*`, 2/4/8 bpp use `atafb_iplan2p{2,4,8}_*`, and Falcon 16 bpp falls back to generic `cfb_*`. `atafb_imageblit()` has a 1-bit font path through line-fill helpers and a non-1-bit path through `c2p_iplan2()`.

Falcon mode changes are staged in `falcon_set_par()` and committed by the vertical blank IRQ handler `falcon_vbl_switcher()` to avoid visible desynchronization. ST/E overscan switching is handled by `st_ovsc_switch()` using Timer B and Atari switch controls.

## Dependencies

This file depends heavily on m68k Atari platform headers and hardware globals from `asm/atarihw.h`, `asm/atariints.h`, `asm/atari_stram.h`, `asm/atarikb.h`, and `asm/io.h`. It uses fbdev core types and helpers from `<linux/fb.h>`, platform-device APIs, IRQ APIs, `fb_get_options()`, `fb_find_mode()`, `fb_videomode_to_modelist()`, cmap helpers, and `register_framebuffer()`. It depends on `atafb.h` for depth-specific draw prototypes and `c2p.h` for chunky-to-planar image conversion.

## Integration Points

- Registered as a platform driver/device pair named `atafb` via `device_initcall(atafb_init)`.
- Exposes a kernel command-line option namespace through `fb_get_options("atafb", ...)`.
- Integrates with fbdev users through `struct fb_info`, cmap management, panning, blanking, mmap, and fbcon drawing callbacks.
- Calls depth-specific modules declared in `atafb.h`, so changes to supported depths or line layout must stay aligned with those files.
- Uses Atari ST-RAM allocation for internal video memory and `ioremap_wt()`/`ioremap()` for external framebuffer and VGA DAC I/O.

## Risks

- Hardware programming is timing-sensitive. Falcon mode changes intentionally defer to VBL, and ST overscan switching relies on delays and interrupt masking.
- Many calculations assume Atari planar/interleaved memory layout, 16-pixel or 32-pixel alignment, and byte offsets derived from `bits_per_pixel`; off-by-one or overflow errors can corrupt framebuffer memory.
- External framebuffer setup trusts boot-supplied physical addresses and dimensions; validation is limited to format and minimum constraints.
- The code maintains global mutable state and notes that the driver cannot be unloaded, which limits lifecycle safety.
- Some branches and ioctl support are conditional or legacy (`FBCMD_*`, external adapters, overscan), so build coverage may be architecture/config dependent.

## Test and Build Signals

- Primary build signal is compiling this file for an Atari/m68k configuration with `CONFIG_FB` and the relevant Atari hardware definitions enabled.
- Runtime smoke signals are successful `atafb_probe()` logs, registered framebuffer, correct default-mode selection, cmap programming, panning, blank/unblank, and fbcon text rendering at 1/2/4/8 bpp plus Falcon 16 bpp.
- Regression tests should exercise mode option parsing (`external:`, `internal:`, `monitorcap:`, `R...`, `hwscroll_...`), each hardware switch path, and clipped `fillrect`, `copyarea`, and `imageblit` operations.
