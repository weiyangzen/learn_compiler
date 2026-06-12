# Research: sources/linux/drivers/video/fbdev/Makefile

## Purpose
This Makefile translates fbdev Kconfig symbols into built objects and subdirectories. It keeps the hardware-specific framebuffer drivers before platform/fallback drivers and makes the selected C source files part of the kernel or modules according to their `CONFIG_*` value.

## Important APIs/Data Structures
The file uses standard kbuild `obj-y` and `obj-$(CONFIG_SYMBOL)` assignments. The relevant mappings are `CONFIG_FB_ACORN -> acornfb.o`, `CONFIG_FB_AMIGA -> amifb.o c2p_planar.o`, `CONFIG_FB_ARC -> arcfb.o`, `CONFIG_FB_ASILIANT -> asiliantfb.o`, and `CONFIG_FB_ARK -> arkfb.o`. It also always descends into `core/`, `omap/`, and `omap2/` using `obj-y`.

## Control Flow
Kbuild expands the object lists after Kconfig has resolved symbols. Hardware drivers are listed first, followed by platform or fallback drivers, and the virtual test framebuffer appears last. Multi-object or directory entries are selected by the same mechanism as single source files.

## Dependencies
The Makefile depends on Kconfig to guard invalid combinations; it does not repeat architecture, bus, or helper constraints. `amifb.o` is paired with `c2p_planar.o`, so Amiga image blit conversion support is compiled whenever `CONFIG_FB_AMIGA` is enabled. The ARK and Asiliant PCI drivers are built only when their Kconfig symbols are active.

## Integration Points
This file is the integration bridge between `Kconfig` and the C drivers. Any rename or split in the C sources must be reflected here, and any new Kconfig symbol must map to an object here to become buildable. The helper libraries selected in Kconfig are not explicitly listed here; they are provided by other fbdev/core build paths.

## Risks
The main risk is symbol/object drift: a driver can be configurable but not built if its object entry is missing or misspelled. Multi-object entries such as `CONFIG_FB_AMIGA += amifb.o c2p_planar.o` can hide a required support-object dependency if future refactoring changes call sites. Ordering also matters for broad legacy framebuffer behavior because platform/fallback drivers are intentionally placed after hardware drivers.

## Test/Build Signals
A configured build should show the expected object in `drivers/video/fbdev/` for each active symbol. For this work item, useful compile checks are `CONFIG_FB_AMIGA`, `CONFIG_FB_ARC=m`, `CONFIG_FB_ARK=m`, and built-in-only configurations for `CONFIG_FB_ACORN` or `CONFIG_FB_ASILIANT` on their supported platforms. Link failures usually indicate a missing helper selection in Kconfig rather than a Makefile dependency.
