# Research: sources/linux/fs/fat/Makefile

## Purpose

`Makefile` defines how the FAT-family filesystem objects are built. It maps configuration symbols to the shared `fat` module/object, the `vfat` long-filename frontend, the `msdos` frontend, and the optional FAT KUnit test object.

## Important APIs and Data Structures

- `obj-$(CONFIG_FAT_FS) += fat.o` builds the shared FAT core.
- `obj-$(CONFIG_VFAT_FS) += vfat.o` builds the VFAT frontend.
- `obj-$(CONFIG_MSDOS_FS) += msdos.o` builds the MSDOS frontend.
- `fat-y := cache.o dir.o fatent.o file.o inode.o misc.o nfs.o` lists the core implementation objects.
- `vfat-y := namei_vfat.o` provides VFAT naming logic.
- `msdos-y := namei_msdos.o` provides MSDOS naming logic.
- `obj-$(CONFIG_FAT_KUNIT_TEST) += fat_test.o` builds optional tests.

## Control Flow

The kernel build system expands the `obj-*` lines according to the selected configuration. When `CONFIG_FAT_FS` is enabled, the core `fat.o` composite object is linked from cache, directory, FAT-entry, file, inode, misc, and NFS-export code. VFAT and MSDOS frontends are separate composite objects containing their respective namei implementations. If the KUnit option is enabled, `fat_test.o` is built alongside the filesystem objects.

## Dependencies

This file depends on Kbuild semantics and the symbols defined in the neighboring FAT `Kconfig`. Source-level dependencies are implied by the object lists: shared FAT behavior comes from the core object set, while VFAT/MSDOS naming behavior is split into frontend-specific files.

## Integration Points

- `Kconfig` controls all configuration symbols referenced here.
- The composite `fat.o` is the base required by both frontend filesystems.
- `vfat.o` and `msdos.o` integrate frontend-specific name lookup and creation behavior with the shared FAT core.
- `fat_test.o` integrates with KUnit when `CONFIG_FAT_KUNIT_TEST` is set.

## Risks

Object list changes can accidentally omit core functionality from the shared FAT module or put frontend-specific behavior into the wrong composite object. Configuration mismatches can produce missing symbols if a frontend is built without the core. Test objects should remain gated by the KUnit configuration to avoid linking test-only code into normal builds.

## Test and Build Signals

Build signals are direct: enabling `CONFIG_FAT_FS` should compile the seven core objects into `fat.o`; enabling `CONFIG_VFAT_FS` should compile `namei_vfat.o` into `vfat.o`; enabling `CONFIG_MSDOS_FS` should compile `namei_msdos.o` into `msdos.o`; enabling `CONFIG_FAT_KUNIT_TEST` should compile `fat_test.o`. A full or modular kernel build with FAT, VFAT, MSDOS, and KUnit combinations is the primary validation signal.
