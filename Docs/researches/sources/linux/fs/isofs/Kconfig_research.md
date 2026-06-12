# Research: sources/linux/fs/isofs/Kconfig

## Purpose
This Kconfig file declares build-time options for ISO9660 filesystem support and its optional extensions. It controls whether the kernel can mount ISO 9660 CD-ROM images, read Microsoft Joliet names, and transparently decompress zisofs files.

## Important APIs and Data Structures
The configuration symbols are `ISO9660_FS`, `JOLIET`, and `ZISOFS`. `ISO9660_FS` is a tristate and selects `BUFFER_HEAD`. `JOLIET` depends on `ISO9660_FS` and selects `NLS`. `ZISOFS` depends on `ISO9660_FS` and selects `ZLIB_INFLATE`.

## Control Flow
There is no runtime flow. Build configuration determines which source files are compiled by the Makefile and which conditional code paths in `inode.c`, `joliet.c`, `rock.c`, and `compress.c` are enabled.

## Dependencies
ISO9660 core depends on buffer-head block mapping. Joliet depends on native language support. zisofs depends on zlib inflate support for compressed Rock Ridge extension data.

## Integration Points
The symbols are consumed by `sources/linux/fs/isofs/Makefile` and by `#ifdef CONFIG_JOLIET` and `#ifdef CONFIG_ZISOFS` blocks across the isofs implementation.

## Risks
Disabling `JOLIET` or `ZISOFS` removes support for media that may otherwise mount with missing names or unreadable compressed files. Enabling options pulls in NLS or zlib code and expands the feature surface.

## Test and Build Signals
Build matrix signals are `ISO9660_FS=y`, `ISO9660_FS=m`, and combinations with `JOLIET` and `ZISOFS`. Runtime tests should mount plain ISO9660, Joliet, Rock Ridge, and zisofs images matching the selected options.
