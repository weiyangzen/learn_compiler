# Research: sources/linux/drivers/md/dm-pcache/Kconfig

## Purpose
This Kconfig entry declares `CONFIG_DM_PCACHE`, an experimental Device Mapper persistent-cache target. The help text frames pcache as a DAX-backed persistent memory cache layer in front of traditional block devices.

## Important APIs/Data Structures
The file defines one tristate option, `DM_PCACHE`, with dependencies on `BLK_DEV_DM` and `DEV_DAX`. It does not define C APIs or data structures, but it controls whether the pcache module sources are eligible for compilation.

## Control Flow
Kernel configuration selects or omits the pcache module through this option. If enabled as built-in or module, the corresponding Makefile object list is used to build the target and support files.

## Dependencies
The explicit dependencies are Device Mapper block-device support and DAX device support. The help text assumes persistent memory or DAX-enabled cache devices and a lower backing block device.

## Integration Points
This file integrates pcache into kernel configuration menus under the surrounding Device Mapper Kconfig hierarchy. `CONFIG_DM_PCACHE` is consumed by the local Makefile through `obj-$(CONFIG_DM_PCACHE)`.

## Risks
The option is labeled experimental and warns against production use without thorough testing. Missing either Device Mapper or DAX support prevents the option from being built. The description promises DAX-backed caching, so implementation correctness depends on the source files handling persistent memory errors and metadata consistency.

## Test/Build Signals
Build validation starts with enabling `CONFIG_DM_PCACHE=m` or `y` in a configuration that also enables `BLK_DEV_DM` and `DEV_DAX`. A successful build should produce the `dm-pcache` object/module from the local Makefile.
