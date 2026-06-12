# Research: sources/linux/drivers/video/fbdev/via/viafbdev.h

## Purpose
`viafbdev.h` declares the fbdev-facing shared state structures, version constants, global output flags, LVDS I2C helpers, and PCI/module lifecycle functions for the VIA fbdev driver.

## Important APIs/Data Structures
`struct viafb_shared` holds chip info, TMDS/LVDS settings, I2C aux bus pointers, active output masks, hardware bitblt callback, cursor VRAM address, proc entries, and `viafb_dev`. `struct viafb_par` holds per-framebuffer memory, depth, IGA path, and pointers into shared setting structures. It declares `via_fb_pci_probe()`, `via_fb_pci_remove()`, `viafb_init()`, `viafb_exit()`, and VT1636 byte helpers.

## Control Flow
No logic executes here. It defines how the main fbdev probe allocates one `viafb_shared` region plus one or two `viafb_par` objects, and how other files access global active-output state.

## Dependencies
It includes or assumes definitions for `viafb_dev`, `tmds_setting_information`, `lvds_setting_information`, `chip_information`, `via_aux_bus`, `viafb_pm_hooks`, and Linux PCI/fb types through surrounding headers.

## Integration Points
`viafbdev.c` owns these structures. `lcd.c`, `vt1636.c`, utility/ioctl code, and core remove paths access the globals and helper prototypes declared here.

## Risks
The shared/per-fb memory layout is manually constructed with alignment in `via_fb_pci_probe()`, so struct size changes can affect allocation assumptions. Many extern globals increase coupling.

## Test/Build Signals
Build catches struct member mismatches across files. Runtime validation should include dual-fb mode, SAMM mode, and teardown to ensure shared pointers and second framebuffer state remain valid.
