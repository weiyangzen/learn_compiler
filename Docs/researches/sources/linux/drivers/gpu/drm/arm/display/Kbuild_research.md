# Research: sources/linux/drivers/gpu/drm/arm/display/Kbuild

## Purpose
This Kbuild file is the Komeda display subdirectory entry point. It conditionally descends into `komeda/` when Komeda support is enabled.

## Important APIs/data structures
The only build rule is `obj-$(CONFIG_DRM_KOMEDA) += komeda/`. There are no C APIs or data structures in this file.

## Control flow
During a kernel build, the parent ARM DRM Makefile enters `display/`; this Kbuild then includes the `komeda/` directory if `CONFIG_DRM_KOMEDA` resolves to built-in or module.

## Dependencies
The dependency is the `DRM_KOMEDA` Kconfig symbol from `display/Kconfig`. The downstream `komeda/Makefile` owns include paths and object lists.

## Integration points
It connects the top-level ARM DRM build to the Komeda-specific build unit.

## Risks
If this rule is absent or the config symbol changes, the Komeda sources become unreachable even when the Kconfig option is selected.

## Test/build signals
Successful `CONFIG_DRM_KOMEDA=y` or `m` builds should enter `drivers/gpu/drm/arm/display/komeda` and produce `komeda.o`.
