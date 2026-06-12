# Research: sources/linux/drivers/gpu/drm/loongson/Makefile

## Purpose
Defines the object list for the Loongson DRM module and binds it to `CONFIG_DRM_LOONGSON`.

## Important APIs/Data Structures
`loongson-y` includes benchmark, CRTC, debugfs, driver, GEM, GFX PLL, I2C, IRQ, output, plane, pixel PLL, probe, TTM, device descriptor, and module entry objects. `obj-$(CONFIG_DRM_LOONGSON)` adds `loongson.o`.

## Control Flow
Kbuild compiles the listed objects and links them into the `loongson` module or built-in object.

## Dependencies
Depends on all listed source files and the selected DRM/TTM/I2C Kconfig dependencies.

## Integration Points
Integrates chip descriptors, module init, PCI driver, KMS, GEM/TTM memory management, display outputs, and debug facilities into one driver.

## Risks
Missing objects would create unresolved symbols, especially because many function pointers are selected through descriptor tables. The listed `lsdc_ttm.o` is outside this work item but is required by included files.

## Test/Build Signals
Build signal is successful link of `loongson.o` when `DRM_LOONGSON` is enabled.
