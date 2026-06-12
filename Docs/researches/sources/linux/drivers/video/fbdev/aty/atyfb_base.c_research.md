# Research: sources/linux/drivers/video/fbdev/aty/atyfb_base.c

## Purpose

`atyfb_base.c` is the core fbdev driver for ATI Mach64 adapters. It owns device discovery, resource mapping, framebuffer registration, fbdev operations, mode validation/programming, palette updates, blanking, panning, vblank waits, suspend/resume, platform-specific setup, and module parameters. It delegates chip-family clock/DAC programming and acceleration to other files through operation tables and fbdev callbacks.

## Important APIs and Data Structures

- `atyfb_ops` is the exported `struct fb_ops` instance installed on each `fb_info`; it wires open/release, read/write/mmap helpers, `fb_check_var`, `fb_set_par`, colormap, pan, blank, ioctl, accelerated drawing, and sync.
- `atyfb_fix` provides the base `fb_fix_screeninfo` identity and packed-pixel defaults.
- `aty_chips[]` maps PCI IDs to Mach64 names, PLL/MCLK/XCLK limits, ECP limits, and feature flags used by `correct_chipset()`.
- `struct pci_mmap_map` describes SPARC-specific mmap virtual-to-physical apertures.
- `default_var` and `defmode` supply the fallback 640x480 mode.
- Module parameters include `noaccel`, `nomtrr`, `vram`, `pll`, `mclk`, `xclk`, `comp_sync`, and `mode`; PowerMac builds also expose `vmode` and `cmode`.
- Core local state includes `reboot_info` guarded by `reboot_lock`, plus optional Atari physical aperture arrays.

## Control Flow

- Module load enters `atyfb_init()`, rejects disabled modesetting, parses boot options when built in, registers the PCI driver, probes Atari devices when enabled, and optionally registers an HP OmniBook reboot notifier.
- PCI probing uses `atyfb_pci_probe()`: remove aperture conflicts, enable the PCI device, reserve BAR memory, allocate `fb_info` plus `atyfb_par`, choose generic or SPARC setup, attach driver data, then call `aty_init()`.
- Generic PCI setup maps MMIO with strong UC where needed, maps framebuffer WC, enables PCI memory space, detects the chipset, optionally reads BIOS frequency/LCD information on i386, and sets the accelerated clock write offset.
- `aty_init()` initializes locks and wait queues, selects DAC/PLL operation tables, derives memory size and aperture layout, saves the current CRTC/PLL state, initializes PLLs, sets WC policy, chooses a startup mode, validates it, optionally enables hardware cursor, allocates the colormap, registers the framebuffer, and initializes mobile backlight support.
- Mode changes go through `atyfb_check_var()` and `atyfb_set_par()`. Validation converts fbdev timing into Mach64 CRTC fields with `aty_var_to_crtc()`, calls the selected PLL `var_to_pll`, converts the result back to `fb_var_screeninfo`, then `atyfb_set_par()` programs CRTC, DAC, PLL, memory control, visual, line length, and acceleration engine state.
- Runtime fbdev operations include `atyfb_pan_display()` for offsets and optional vblank-synchronized panning, `atyfb_ioctl()` for `FBIO_WAITFORVSYNC` and debug-only Mach64 clock/feature commands, `atyfb_blank()` for CRTC and LCD power bits, and `atyfb_setcolreg()` for palette/pseudo-palette state.
- Suspend and resume flow through `atyfb_pci_suspend_late()` and `atyfb_pci_resume()`: suspend locks the console, suspends fbdev, idles/resets acceleration, blanks, records asleep state, optionally enters PowerMac power management; resume restores chip state, calls `atyfb_set_par()`, resumes fbdev, and unblanks.
- Removal restores saved mode and PLL, unregisters backlight/framebuffer, removes WC state, unmaps resources, releases regions, and frees `fb_info`.

## Dependencies

- Linux fbdev, PCI, aperture, memory mapping, interrupt, reboot notifier, DMI, console, backlight, and PM APIs.
- Mach64 register definitions and MMIO helpers from the included Mach64/aty headers.
- Conditional platform code for PowerMac, SPARC, Atari, i386 BIOS parsing, BootX text, and PMU/backlight support.
- DAC/PLL providers from the Mach64 GX/CT support files and acceleration/cursor providers from the Mach64 acceleration and cursor files.

## Integration Points

- Exports a PCI driver named `atyfb` with a Mach64 PCI ID table.
- Installs `atyfb_ops` into `fb_info`, so fbcon and userspace fbdev ioctls enter this file for mode setting, panning, blanking, palette, mmap, and vblank waits.
- Uses `par->dac_ops` and `par->pll_ops` to isolate chip-specific RAMDAC and clock programming.
- Calls `aty_init_engine()`, `aty_reset_engine()`, `wait_for_idle()`, and accelerated fbops implemented outside this file.
- Uses `aty_init_cursor()` for integrated CT-family cursor support when acceleration is enabled.
- Uses optional PowerMac backlight registration and LCD register helpers for mobile panels.
- The reboot notifier restores saved hardware state for a DMI-matched HP OmniBook before restart.

## Risks

- The file programs hardware registers directly; ordering, bit masks, and delay assumptions are critical for old chip variants and platform firmware interactions.
- `atyfb_ops` is a global structure but `atyfb_set_par()` mutates its `fb_sync` pointer based on the current mode's acceleration flag, which can be surprising if multiple devices have different acceleration settings.
- Several platform paths rely on compile-time conditionals and firmware-provided state, so behavior differs substantially across PCI, SPARC, PowerMac, Atari, and i386 BIOS paths.
- VRAM sizing and framebuffer length adjustment must avoid overlapping the GUI register aperture; mistakes can expose MMIO through framebuffer memory or hide usable VRAM.
- Vblank panning depends on IRQ setup and re-enable logic; missed interrupts can leave pending panning or return `-ETIMEDOUT`.
- Suspend/resume and reboot restore saved CRTC/PLL state but must coexist with external firmware expectations and fbdev console locking.

## Test and Build Signals

- Compile coverage depends on `CONFIG_FB_ATY`, `CONFIG_FB_ATY_GX`, `CONFIG_FB_ATY_CT`, `CONFIG_PCI`, `CONFIG_PM_SLEEP`, `CONFIG_FB_ATY_BACKLIGHT`, `CONFIG_FB_ATY_GENERIC_LCD`, and platform options such as PowerMac, SPARC, Atari, and i386.
- Useful build signal is successful compilation across at least CT and GX configurations because this file selects both operation-table families.
- Runtime smoke signals are framebuffer registration logs, correct detected chip/RAM/clock messages, functional mode setting via `fbset`, palette changes, panning, blank/unblank, and accelerated console drawing.
- Hardware validation should include `FBIO_WAITFORVSYNC`, suspend/resume, module unload/reload, reboot on the HP OmniBook quirk path if available, and startup modes from both explicit `mode=` and defaults.
