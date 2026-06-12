# Research: sources/linux/fs/adfs/Kconfig

## Purpose
Defines configuration for the Acorn Disc Filing System driver.

## Important APIs/data structures
Important symbols are `ADFS_FS`, `ADFS_FS_RW`, and `ADFS_FS_YES`. The main filesystem is tristate, read-write support is optional and depends on `ADFS_FS`, and `ADFS_FS_YES` is an internal bool for built-in/module state simplification.

## Control flow
Kconfig exposes ADFS under miscellaneous filesystems, lets users enable read-only or read-write support, and uses helper selection for build logic.

## Dependencies
Depends on the misc filesystem menu sourcing this file and on block filesystem infrastructure implied by the driver.

## Integration points
Controls whether `fs/adfs/Makefile` builds the ADFS objects and whether directory update paths permit writes.

## Risks
Read-write support is explicitly experimental/risky; enabling it activates mutation paths in directory and inode code. Config helper consistency matters for module versus built-in builds.

## Test/build signals
Build signals are `CONFIG_ADFS_FS` selecting `adfs.o` and `CONFIG_ADFS_FS_RW` allowing write paths such as `adfs_dir_update`.
