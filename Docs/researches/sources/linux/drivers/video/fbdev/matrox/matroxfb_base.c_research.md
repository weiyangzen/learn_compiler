# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_base.c

## Purpose
This file is the core PCI fbdev driver for Matrox Millennium, Mystique, G100, G200, G400, G450, and G550 devices. It owns PCI probing/removal, framebuffer registration, mode validation and programming, color maps, panning, blanking, vsync interrupts, output ioctls, module/boot parameters, and the subdriver registry used by optional Matrox modules.

## Important APIs and Data Structures
Important fbdev operations are `matroxfb_open()`, `matroxfb_release()`, `matroxfb_check_var()`, `matroxfb_set_par()`, `matroxfb_setcolreg()`, `matroxfb_pan_display()`, `matroxfb_blank()`, and `matroxfb_ioctl()` through `matroxfb_ops`. Exported APIs are `matroxfb_register_driver()`, `matroxfb_unregister_driver()`, `matroxfb_wait_for_sync()`, and `matroxfb_enable_irq()`. Core probe data includes `dev_list[]`, `struct board`, `struct video_board`, `vesafb_defined`, `colors[]`, `vesamap[]`, and many module parameters. Per-device state is `struct matrox_fb_info` from `matroxfb_base.h`.

## Control Flow
Initialization parses module or boot options, normalizes VESA/default timing parameters, and registers `matroxfb_driver` with PCI. `matroxfb_probe()` removes aperture conflicts, matches `dev_list[]`, enables the PCI device, allocates `matrox_fb_info`, initializes locks/waitqueues, and calls `initMatrox2()`. `initMatrox2()` selects the low-level DAC switch, maps MMIO and framebuffer memory, configures PCI options, reads BIOS/PINS, preinitializes hardware, detects VRAM, sets defaults, registers the framebuffer, and forces hardware initialization if fbcon did not already do it. Mode setting flows through `matroxfb_decode_var()` into `matroxfb_set_par()`, which computes timing, invokes output compute hooks, calls the low-level switch `init`/`restore`, programs panning, starts outputs, and initializes acceleration.

## Dependencies
The file depends on fbdev, PCI, aperture conflict removal, interrupt handling, NVRAM/PowerMac mode helpers when enabled, Matrox misc/DAC/accel/MAVEN/CRTC2/G450 headers, user-copy helpers, write-combining APIs, I/O port and MMIO mapping, and the public `linux/matroxfb.h` ioctl ABI.

## Integration Points
Low-level output drivers plug in through `struct matrox_switch` selected in the board table. Optional modules such as I2C and CRTC2 plug in through the exported `struct matroxfb_driver` registry. fbdev clients use the registered `fb_info` and ioctls for vblank, vsync, output routing, output mode, and V4L2-style controls. `macmodes` integration supplies PowerMac `vmode`/`cmode` startup modes.

## Risks
The base driver coordinates many hardware resources, so failure unwinding must release MMIO regions, framebuffer mappings, write-combining state, IRQs, subdrivers, and framebuffer registration in the right order. Mode validation mutates requested `fb_var_screeninfo` to fit hardware, including 4 MB boundary workarounds. IRQ enablement is shared by vsync waits and pan-at-vblank. Output routing can conflict with CRTC2 and DFP constraints. Many startup parameters affect low-level memory and bus initialization, increasing configuration risk.

## Test and Build Signals
Build coverage should include all chip-family Kconfig combinations plus module and built-in paths. Runtime signals include PCI probe logs naming the Matrox board, successful framebuffer registration, correct VRAM detection, clean mode setting at supported depths, working panning and `FBIO_WAITFORVSYNC`, correct output connection ioctls, and clean removal without leaked subdrivers or mapped regions.
