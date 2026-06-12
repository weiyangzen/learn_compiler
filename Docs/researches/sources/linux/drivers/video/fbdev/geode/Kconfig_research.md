# Research: sources/linux/drivers/video/fbdev/geode/Kconfig

## Purpose
`geode/Kconfig` defines the configuration menu for AMD Geode framebuffer support. It gates the Geode family option and the individual LX, GX, and GX1 framebuffer drivers.

## Important APIs/Data Structures
The configuration symbols are `FB_GEODE`, `FB_GEODE_LX`, `FB_GEODE_GX`, and `FB_GEODE_GX1`. The individual driver symbols are tristate and select `FB_IOMEM_HELPERS`.

Dependencies restrict the family to fbdev, PCI, non-UML, and x86 or compile-test builds. Help text documents the module names: `lxfb`, `gxfb`, and `gx1fb`.

## Control Flow
Kconfig evaluation first exposes `FB_GEODE` as a boolean family gate. The LX/GX/GX1 tristate entries depend on that family gate and select the common fbdev IOMEM helper support needed by their driver objects.

## Dependencies
This file depends on the broader kernel Kconfig system and fbdev/PCI architecture symbols. It is paired with `geode/Makefile`, which maps these symbols to module objects.

## Integration Points
Kernel configuration uses these symbols to decide which Geode framebuffer drivers are built into the kernel or as modules. The selections drive object composition in the local Makefile and enable the core source files for the specific Geode generations.

## Risks
The family option is `bool`, so individual modules cannot be selected unless the family is enabled. Architecture restrictions intentionally avoid unsupported targets, with compile-test allowed only through x86. Missing `FB_IOMEM_HELPERS` selection would break the generated fb_ops helpers, so the select lines are important.

## Test/Build Signals
Build signals include menu visibility under fbdev, successful `m`, `y`, and `n` combinations for LX/GX/GX1, and object generation matching `lxfb`, `gxfb`, and `gx1fb`.
