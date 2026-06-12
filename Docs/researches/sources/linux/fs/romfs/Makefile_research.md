# Research: sources/linux/fs/romfs/Makefile

## Purpose
This Makefile declares the ROMFS object composition for kernel builds.

## Important APIs and Data Structures
- `obj-$(CONFIG_ROMFS_FS) += romfs.o` builds the ROMFS module or built-in object when configured.
- `romfs-y := storage.o super.o` makes storage access and superblock logic the baseline object list.
- `romfs-$(CONFIG_ROMFS_ON_MTD) += mmap-nommu.o` conditionally adds NOMMU MTD mmap support inside an `ifneq ($(CONFIG_MMU),y)` block.

## Control Flow
If `CONFIG_ROMFS_FS` is unset, nothing from this directory is built. When enabled, `romfs.o` is linked from `storage.o` and `super.o`. On NOMMU builds with MTD backend support, `mmap-nommu.o` is also linked to override read-only file operations with direct MTD mmap helpers.

## Dependencies
The Makefile depends on symbols defined by `Kconfig`: `CONFIG_ROMFS_FS`, `CONFIG_ROMFS_ON_MTD`, and `CONFIG_MMU`. It assumes `super.o` exists elsewhere in the same directory even though it is outside this work-item scope.

## Integration Points
The object list controls whether `internal.h` resolves `romfs_ro_fops` to `generic_ro_fops` or to the implementation in `mmap-nommu.c`. `storage.o` is always present for configured ROMFS and contains backend dispatch for block and MTD storage.

## Risks
If `mmap-nommu.o` were accidentally built for MMU, it would expose NOMMU-specific operations in the wrong environment. If it were omitted from NOMMU MTD builds, `romfs_ro_fops` would not provide direct MTD mapping support.

## Test and Build Signals
Build matrix signals are straightforward: `CONFIG_ROMFS_FS=n` builds no ROMFS object, `=y` links built-in `romfs.o`, and `=m` builds the module. NOMMU plus `ROMFS_ON_MTD` should include `mmap-nommu.o`; MMU builds should not.
