# Research: sources/linux/drivers/video/fbdev/aty/aty128fb.c

## Purpose

`aty128fb.c` is the fbdev driver for ATI Rage128 and Rage128 Pro PCI/AGP cards. It handles PCI probing, MMIO/framebuffer mapping, BIOS/PLL discovery, mode validation and programming, palette and panning operations, optional PowerMac/backlight behavior, suspend/resume, and driver module registration.

## Important APIs and Data Structures

- `aty128_pci_tbl` maps ATI Rage128 PCI IDs to chip-generation enum values such as `rage_128`, `rage_128_pro`, `rage_M3`, `rage_M4`, and `rage_128_ultra`.
- `struct aty128fb_par` is the private state: CRTC registers, PLL registers, DDA FIFO registers, constants, MMIO base, VRAM size, chip generation, memory timing info, write-combining cookie, FIFO/blitter state, output state, PCI device, sleep flags, palette caches, and pseudo palette.
- `struct aty128_crtc`, `struct aty128_pll`, `struct aty128_ddafifo`, `struct aty128_constants`, and `struct aty128_meminfo` capture programmed mode components and hardware limits.
- `aty128fb_ops` provides fbdev callbacks: check/set var, setcolreg, pan, blank, ioctl, and sync.
- Register access wrappers `_aty_ld_le32()`, `_aty_st_le32()`, `_aty_ld_8()`, `_aty_st_8()`, `_aty_ld_pll()`, and `_aty_st_pll()` centralize MMIO/PLL access.

## Control Flow

Module init parses boot/module options, checks `fb_modesetting_disabled("aty128fb")`, and registers `aty128fb_driver`. PCI probe removes conflicting apertures, enables the PCI device, reserves framebuffer and MMIO BARs, allocates `fb_info`, maps MMIO and framebuffer memory, reads VRAM size, tests scratch register access, obtains BIOS PLL data when possible, fills fallback timings, stores driver data, and calls `aty128_init()`.

`aty128_init()` logs card identity, installs fb ops, picks a default mode from command-line, Mac mode tables, or `defaultmode`, validates it, configures DAC state, disables bus mastering, allocates a cmap, initializes the acceleration engine, registers the framebuffer, and optionally initializes backlight support.

Mode programming flows through `aty128fb_check_var()` and `aty128fb_set_par()`. `aty128_decode_var()` converts fbdev var into CRTC, PLL, and DDA FIFO register state. `aty128fb_set_par()` disables interfering blocks, blanks video, writes CRTC/PLL/FIFO registers, handles endian aperture config, restores video, updates `fix.line_length` and visual, toggles LCD/CRT on M3, and initializes the engine if acceleration is enabled.

Runtime callbacks update CRTC offset for panning, write DAC palette entries including 5-6-5 special handling, blank/unblank CRT/LCD outputs, expose M3 mirror ioctl state, and wait for engine idle in `fb_sync`. Suspend paths lock console, suspend fbdev, idle/reset the engine, blank output, set sleep flags, optionally call PowerMac AGP hooks, and program suspend state. Resume reverses the process and restores mode, pan, cmap, and blanking.

## Dependencies

The file depends on PCI, aperture conflict handling, fbdev, module params, MMIO, console locking, optional PowerMac machine/backlight/BootX APIs, and `<video/aty128.h>` register definitions. It uses generic framebuffer helpers such as `fb_find_mode()`, `fb_alloc_cmap()`, `register_framebuffer()`, `fb_pan_display()`, `fb_set_cmap()`, and `arch_phys_wc_add()`.

## Integration Points

- Built by `aty/Makefile` when `CONFIG_FB_ATY128` is enabled.
- Registers a PCI driver named `aty128fb` and exposes a framebuffer to fbdev/fbcon.
- Uses module/boot parameters `mode_option` and `nomtrr`; built-in setup additionally parses `lcd:`, `crt:`, `backlight:`, `vmode:`, and `cmode:` options under matching configs.
- Optional backlight integration registers a backlight device for Rage M3 laptops.
- Power-management integration uses `dev_pm_ops` for suspend, hibernate, freeze, thaw, restore, and resume.

## Risks

- The inspected source contains suspicious syntax fragments: a duplicated `_aty_st_8()` declaration line and an extra brace-looking fragment in the PowerMac `cmode:` option parsing block. These are build-risk signals in this subset as provided.
- Mode programming touches many hardware blocks and depends on correct PLL/DDA calculations; bad BIOS data or fallback constants can produce out-of-range modes.
- FIFO/idle wait loops reset the engine after long polling, which can hide hangs but may disrupt active operations.
- Palette handling for 16 bpp caches split green/red/blue slots and is easy to regress.
- Resource cleanup has many probe error labels; any new allocation must join the correct unwind path.

## Test and Build Signals

- Build with `CONFIG_FB_ATY128`, plus representative x86 and PowerMac/backlight configurations, is the first signal.
- Runtime probe should reserve BARs, map MMIO/framebuffer, pass `register_test()`, identify BIOS or fallback timings, register fbdev, and optionally add write combining.
- Functional tests should cover mode setting at 8/15/16/24/32 bpp, panning with xoffset alignment and 24 bpp offset handling, palette programming, blank/unblank, M3 LCD/CRT mirror ioctls, acceleration sync, removal, and suspend/resume.
