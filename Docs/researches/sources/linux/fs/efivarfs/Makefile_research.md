# Research: sources/linux/fs/efivarfs/Makefile

## Purpose
This Makefile defines how the EFI Variable filesystem objects are combined into the efivarfs built-in object or module.

## Important APIs/Data Structures
It maps `obj-$(CONFIG_EFIVAR_FS)` to `efivarfs.o` and defines `efivarfs-objs` as `inode.o file.o super.o vars.o`.

## Control Flow
There is no runtime flow. Kbuild evaluates `CONFIG_EFIVAR_FS` and, when enabled, links the four listed translation units into the efivarfs target.

## Dependencies
The Makefile depends on the Kbuild object aggregation convention and the `EFIVAR_FS` Kconfig symbol.

## Integration Points
The file ties together the VFS inode/file operations, mount/superblock lifecycle, and EFI variable helper layer. It also determines that `internal.h` remains header-only and is not compiled separately.

## Risks
Forgetting to list a new source file would cause unresolved symbols or missing feature code. Removing any current object would break core operations: file IO, inode creation, mount registration, or EFI runtime variable access.

## Test/Build Signals
Successful `CONFIG_EFIVAR_FS=y` or `m` builds should compile all four objects and link them into `efivarfs.o`. Link errors for efivarfs symbols usually point back to this aggregation list or conditional compilation mismatches.
