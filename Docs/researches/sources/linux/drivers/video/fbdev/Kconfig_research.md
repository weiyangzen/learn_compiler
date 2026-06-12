# Research: sources/linux/drivers/video/fbdev/Kconfig

## Purpose
This file defines the fbdev Kconfig menu and all legacy framebuffer driver configuration symbols under `drivers/video/fbdev`. For this work item, it is the authoritative build-time contract for `FB_ACORN`, `FB_AMIGA`, `FB_AMIGA_OCS`, `FB_AMIGA_ECS`, `FB_AMIGA_AGA`, `FB_ARC`, `FB_ASILIANT`, and `FB_ARK`, plus their common helpers such as `FB`, `FB_SVGALIB`, and selected memory or cfb helper symbols.

## Important APIs/Data Structures
The main public symbols are Kconfig entries rather than C APIs. `menuconfig FB` enables native fbdev drivers and selects `FB_CORE` and `FB_NOTIFY`. Driver symbols use `tristate` or `bool` depending on whether the driver can be modular and on platform constraints. Helper selections include `FB_IOMEM_HELPERS`, `FB_IOMEM_FOPS`, `FB_SYSMEM_HELPERS_DEFERRED`, `FB_CFB_FILLRECT`, `FB_CFB_COPYAREA`, `FB_CFB_IMAGEBLIT`, `FB_SVGALIB`, `VGASTATE`, and `FONT_8x16` for framebuffer console cases.

## Control Flow
Kconfig evaluation begins at `FB`; if disabled, most dependent entries disappear or cannot be selected. Platform-specific drivers then gate on architecture and bus symbols. `FB_ACORN` is only available for built-in fbdev on `ARM && ARCH_ACORN`. `FB_AMIGA` is available on `AMIGA` and exposes three chipset booleans. `FB_ARC` allows x86 or compile-test builds with I/O port support. `FB_ASILIANT` requires built-in fbdev and PCI. `FB_ARK` requires fbdev, PCI, I/O ports, and tile blitting.

## Dependencies
`FB_ACORN` selects `FB_IOMEM_HELPERS` and cannot be modular because it depends on `FB = y`. `FB_AMIGA` selects `FB_IOMEM_FOPS`; its OCS/ECS/AGA suboptions depend on `FB_AMIGA`. `FB_ARC` selects deferred system-memory helpers because the LCD is updated from a shadow buffer. `FB_ASILIANT` selects `FB_IOMEM_HELPERS`. `FB_ARK` selects cfb drawing helpers, I/O memory fops, SVGALIB, VGASTATE, and console font support when framebuffer console is enabled.

## Integration Points
The symbols here map directly to object selection in `drivers/video/fbdev/Makefile`: `CONFIG_FB_ACORN` builds `acornfb.o`, `CONFIG_FB_AMIGA` builds `amifb.o c2p_planar.o`, `CONFIG_FB_ARC` builds `arcfb.o`, `CONFIG_FB_ASILIANT` builds `asiliantfb.o`, and `CONFIG_FB_ARK` builds `arkfb.o`. The helper selections also determine which generic fbdev operation macros and support functions are available to the C files.

## Risks
Several entries are tied to old hardware and architecture-specific assumptions, so `COMPILE_TEST` availability is uneven. Built-in-only symbols such as `FB_ACORN` and `FB_ASILIANT` prevent module coverage even if adjacent drivers are modular. Missing helper selections can become link failures when a driver uses generic fbdev operation macros. Enabling legacy VGA/PCI drivers beside DRM or firmware framebuffers can conflict over apertures or VGA resources, so the C drivers often remove conflicting devices at probe time.

## Test/Build Signals
The most direct signal is Kconfig resolution: each target symbol should select its helper dependencies and appear in `.config` only when dependency expressions are satisfied. Build coverage should check at least one config path for `FB=y`, one for `FB=m` where permitted, and architecture constraints for Acorn and Amiga. Object-level confirmation comes from the Makefile entries driven by these symbols.
