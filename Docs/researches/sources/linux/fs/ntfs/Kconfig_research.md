# Research: sources/linux/fs/ntfs/Kconfig

## Purpose
This Kconfig file declares build options for the legacy NTFS filesystem driver, its debug support, and POSIX ACL support.

## Important APIs/Data Structures
The symbols are `NTFS_FS`, `NTFS_DEBUG`, and `NTFS_FS_POSIX_ACL`. `NTFS_FS` is tristate, selects `NLS` and `FS_IOMAP`, and builds the `ntfs` module when modular. `NTFS_DEBUG` depends on `NTFS_FS`. `NTFS_FS_POSIX_ACL` depends on `NTFS_FS` and selects `FS_POSIX_ACL`.

## Control Flow
There is no runtime control flow. Build-time selection determines whether NTFS source files compile, whether `DEBUG` is defined by the Makefile, and whether ACL support is included elsewhere in the driver.

## Dependencies
The driver depends on native language support and iomap infrastructure. Debug and ACL options depend on the main filesystem option.

## Integration Points
The adjacent Makefile uses `CONFIG_NTFS_FS` to build `ntfs.o` and `CONFIG_NTFS_DEBUG` to add `-DDEBUG`. NTFS address-space operations in `aops.c` rely on `FS_IOMAP` selected here.

## Risks
Enabling debug can significantly slow the filesystem, as the help text warns. ACL support is Linux-specific and may not interoperate with Windows interpretation. Since `NTFS_FS` is tristate, source must support built-in and module builds.

## Test/Build Signals
Build matrix signals include `NTFS_FS=y`, `m`, and disabled, plus debug and ACL combinations. Runtime signals include mounting NTFS volumes, reading files through iomap paths, debug message control, and ACL behavior when enabled.
