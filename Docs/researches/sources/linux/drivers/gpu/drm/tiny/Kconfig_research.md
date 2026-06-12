# Research: sources/linux/drivers/gpu/drm/tiny/Kconfig

## Purpose
Defines configuration options for small DRM drivers in the `tiny` directory, including Apple Touch Bar support and several simple PCI, USB, SPI, and panel drivers.

## Important APIs/Data Structures
Relevant to this work item is `config DRM_APPLETBDRM`, a tristate for Apple Touch Bars depending on `DRM`, `USB`, `MMU`, and `X86 || COMPILE_TEST`, selecting shmem GEM and KMS helpers. Other configs define build-time gates for ARC PGU, Bochs, Cirrus QEMU, GM12U320, MIPI DBI panel, PIXPAPER, and tinydrm SPI panel drivers.

## Control Flow
Kconfig options determine which tiny DRM source objects are compiled by the Makefile.

## Dependencies
Dependencies and selected helper subsystems are declared per driver.

## Integration Points
`DRM_APPLETBDRM` controls compilation of `appletbdrm.o` in the local Makefile.

## Risks
The file covers many drivers, so broad edits can unintentionally affect unrelated build targets. Dependency omissions usually show as link or probe-time helper failures.

## Test/Build Signals
Expected signals are successful Kconfig resolution and object inclusion for selected tiny DRM drivers.
