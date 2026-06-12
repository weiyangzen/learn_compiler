# Research: sources/linux/fs/openpromfs/Makefile

## Purpose
This Makefile wires the Sun OpenPROM filesystem into the Linux build. It builds the `openpromfs` object when `CONFIG_SUN_OPENPROMFS` is enabled.

## Important APIs and Data Structures
The build variables are `obj-$(CONFIG_SUN_OPENPROMFS)` and `openpromfs-objs`. The composite module or built-in object is named `openpromfs.o`, and its only listed implementation object is `inode.o`.

## Control Flow
Kbuild evaluates `CONFIG_SUN_OPENPROMFS`; when enabled as built-in or module, it includes `openpromfs.o` in the fs build. Kbuild then expands `openpromfs-objs := inode.o`, so `sources/linux/fs/openpromfs/inode.c` provides the filesystem implementation.

## Dependencies
The file depends on the Kbuild system and the `CONFIG_SUN_OPENPROMFS` configuration symbol. It implicitly depends on `inode.c` compiling against OpenPROM, proc-like filesystem, and VFS interfaces.

## Integration Points
The Makefile is the only build integration point for the OpenPROM filesystem directory. It connects the configuration option to the module object that registers the `openpromfs` filesystem at runtime.

## Risks
Because there is a single implementation object, any missing dependency or architecture guard must be handled by configuration rather than by per-object selection here. Renaming `inode.c` or adding new implementation files requires keeping `openpromfs-objs` synchronized.

## Test and Build Signals
Build validation is enabling `CONFIG_SUN_OPENPROMFS=y` or `m` and confirming that `openpromfs.o` links from `inode.o`. Runtime validation comes from successful filesystem registration and mount of `openpromfs` on supported OpenPROM platforms.
