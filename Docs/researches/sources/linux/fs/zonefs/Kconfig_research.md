# Research: sources/linux/fs/zonefs/Kconfig

## Purpose
This Kconfig entry exposes the `ZONEFS_FS` filesystem option. It allows zonefs to be built as disabled, built-in, or module support for zoned block devices.

## Important APIs and Data Structures
- `config ZONEFS_FS` is a tristate option named "zonefs filesystem support".
- It depends on `BLOCK` and `BLK_DEV_ZONED`.
- It selects `FS_IOMAP` and `CRC32`.

## Control Flow
There is no runtime control flow. During kernel configuration, enabling `ZONEFS_FS` makes the zonefs objects eligible for compilation and ensures iomap and CRC32 support are enabled.

## Dependencies
The dependency on `BLK_DEV_ZONED` ensures zoned block APIs are present. `FS_IOMAP` is required by zonefs file I/O paths, and `CRC32` is required for superblock checksum validation.

## Integration Points
The Makefile uses `CONFIG_ZONEFS_FS` to build `zonefs.o`. The source files under `fs/zonefs` assume the selected dependencies exist when compiled.

## Risks
Incorrect dependency declarations would create build failures or allow runtime configurations without required block-zone or iomap support. The help text is minimal, so users must already understand that zonefs exposes zoned block device zones as files.

## Test and Build Signals
Build signals are `CONFIG_ZONEFS_FS=y` and `CONFIG_ZONEFS_FS=m` builds, plus disabled builds where zonefs objects are not compiled. Kconfig dependency tests should verify the option is hidden unless block and zoned block support are enabled.
