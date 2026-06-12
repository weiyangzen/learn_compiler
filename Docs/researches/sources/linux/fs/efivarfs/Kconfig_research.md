# Research: sources/linux/fs/efivarfs/Kconfig

## Purpose
This Kconfig entry defines the selectable EFI Variable filesystem feature, exposing efivarfs as a tristate filesystem that depends on EFI firmware support.

## Important APIs/Data Structures
The configuration symbol is `EFIVAR_FS`. It is tristate, depends on `EFI`, defaults to module, and describes the resulting module name `efivarfs`.

## Control Flow
There is no runtime control flow in this file. During kernel configuration, enabling `EFIVAR_FS` selects whether the efivarfs object list in the Makefile is built in, built as a module, or omitted.

## Dependencies
The only explicit dependency is `EFI`, which ensures EFI variable runtime services and related kernel support are present before the filesystem is offered.

## Integration Points
The symbol is consumed by `fs/efivarfs/Makefile` through `obj-$(CONFIG_EFIVAR_FS)`. It gates compilation of inode, file, superblock, and variable access support for the efivarfs filesystem.

## Risks
The default module setting means configurations with EFI may build efivarfs unless explicitly disabled. Users without a need for EFI variable mutation are advised to select N by the help text because the filesystem exposes firmware variables.

## Test/Build Signals
Build signals are visible in `.config` as `CONFIG_EFIVAR_FS=y`, `m`, or unset. With `m`, the expected output module is `efivarfs.ko`; with EFI disabled, this option should not be selectable.
