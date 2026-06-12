# Research: sources/linux/drivers/video/fbdev/s3fb.c

## Purpose
`s3fb.c` is a PCI fbdev driver for legacy S3 Trio and ViRGE adapters. It maps the linear framebuffer, programs VGA/SVGA CRTC/sequencer/graphics registers for requested modes, optionally reads monitor EDID over a bit-banged DDC bus, supports text/tile and packed-pixel modes, and preserves/restores VGA state across open/release and power management.

## Important APIs and Data Structures
- `struct s3fb_info` tracks chip identity, revision, memory clock, write-combining cookie, saved VGA state, open reference count, pseudo-palette, and optional DDC adapter/MMIO state.
- `s3fb_formats` enumerates fbdev/SVGA formats for text, 1/2/4/8/16/24/32 bpp with bitfields, visual type, and alignment steps.
- `s3_timing_regs` maps logical CRT timings to S3 CRTC register bitfields for the `svga_*` helpers.
- `s3_devices` maps PCI IDs to concrete or undecided chip classes; `s3_identification()` resolves ambiguous IDs by reading extended CRTC registers.
- `s3fb_ops` exposes open/release, check/set mode, cmap, blank, pan, blit capability, and default framebuffer IO operations.

## Control Flow
- Module init checks `fb_modesetting_disabled("s3fb")`, parses boot/module options, and registers the PCI driver.
- `s3_pci_probe()` ignores non-primary VGA devices, removes conflicting apertures, allocates `fb_info`, enables PCI, reserves BARs, maps BAR0 write-combined, derives VGA I/O base, unlocks S3 registers, identifies the chip, computes usable VRAM and MCLK, then restores lock registers.
- If DDC is enabled, probe maps the MMIO DDC register for chips that need it, registers an `i2c_algo_bit` adapter, reads EDID, builds a modelist, and chooses a best display mode. Without EDID or mode option it defaults to `640x480-8@60`.
- `s3fb_check_var()` matches the requested fb format, enforces ViRGE VX 24/32 bpp restrictions, aligns virtual X, validates memory size, validates SVGA timings, and computes PLL divisors for the requested pixel clock.
- `s3fb_set_par()` unlocks registers, blanks display, resets baseline VGA state, enables linear framebuffer access, writes timing/offset/PLL/depth-specific S3 registers, configures tile/pixmap capabilities, and unblanks output.
- Open saves VGA cmap/fonts/mode and current S3 registers on first user; release restores them on the final close. Suspend/resume use the open count to decide whether to put hardware into low-power sequencer state or reprogram the mode.

## Dependencies
- Depends on PCI, aperture conflict removal, fbdev core, `linux/svga.h` helpers, VGA register helpers from `<video/vga.h>`, console locking, MTRR/write-combining APIs, and optional `i2c-algo-bit`.
- Uses legacy VGA I/O register access via `vgabase` derived from PCI bus resources.
- Optional EDID support requires `CONFIG_FB_S3_DDC`.

## Integration Points
- Registers as PCI driver `s3fb` with `MODULE_DEVICE_TABLE(pci, s3_devices)`.
- Competes with other VGA/DRM/fb drivers through aperture removal and primary-device filtering.
- Exposes fbdev mode setting and colormap APIs to fbcon and userspace.
- Optional DDC adapter is registered as a child of the framebuffer device for monitor probing.

## Risks
- Hardware programming is highly chip-specific and depends on undocumented register quirks; several comments mark hacks and uncertain DDR/Streams behavior.
- The driver intentionally leaves `pci_disable_device()` commented out in error/remove paths, which may be historical but affects PCI lifecycle expectations.
- Memory size detection is register-derived and can be wrong on unusual boards, leading to rejected modes or unsafe visible memory assumptions.
- Open/release VGA restore depends on balanced reference counting and console locking; misuse can leave hardware in programmed fb mode.
- DDC MMIO mapping is separate from framebuffer BAR mapping and may fail, reducing mode detection quality.

## Test and Build Signals
- Build requires `CONFIG_FB_S3` and the generic SVGA/VGA/fbdev helpers; optional DDC paths require I2C bit-banging support.
- Probe logs should identify the S3 chip, PCI device name, RAM size, and MCLK.
- Functional signals include successful `register_framebuffer()`, mode switches through `fbset`, panning, blank/unblank, text acceleration/tile operations, and correct cmap behavior in 8 bpp.
- Hardware suspend/resume testing is important because resume re-unlocks registers and reruns `s3fb_set_par()` only when the device had active opens.
