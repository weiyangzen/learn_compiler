# Research: sources/linux/fs/freevxfs/Kconfig

## Purpose
This Kconfig entry exposes the FreeVxFS filesystem driver as `CONFIG_VXFS_FS`. It describes the supported VERITAS VxFS-compatible on-disk formats and limits the driver to read-only access.

## Important APIs/Data Structures
The key configuration symbol is `VXFS_FS`, a tristate option. It depends on `BLOCK` and selects `BUFFER_HEAD`, matching the implementation's block-device and buffer-cache usage.

## Control Flow
There is no runtime control flow. At configuration time, enabling this option builds FreeVxFS built-in or as the `freevxfs` module; leaving it disabled excludes the driver.

## Dependencies
The driver requires block device support and forces buffer-head support. The help text identifies tested platforms and notes that OS-specific VxFS implementations can vary in endianness and superblock offset.

## Integration Points
The symbol is consumed by the FreeVxFS Makefile. The runtime filesystem type remains `vxfs`, while the loadable module is named `freevxfs`.

## Risks
The help text states only VxFS versions 2, 3, and 4 are supported and only read-only access is available. Users may confuse the module name with the mount type, but the help text explicitly distinguishes them.

## Test/Build Signals
Build signals are `CONFIG_VXFS_FS=y` for built-in or `CONFIG_VXFS_FS=m` for module build. A valid configuration also enables `BUFFER_HEAD` through `select`.
