# Research: sources/linux/fs/romfs/Kconfig

## Purpose
This Kconfig file defines whether the read-only ROMFS filesystem is built and which storage backends it supports: block devices, MTD devices, or both.

## Important APIs and Data Structures
- `config ROMFS_FS` is a tristate option gated by `BLOCK || MTD`.
- The `choice` block selects one backing-store strategy: `ROMFS_BACKED_BY_BLOCK`, `ROMFS_BACKED_BY_MTD`, or `ROMFS_BACKED_BY_BOTH`.
- `ROMFS_ON_BLOCK` and `ROMFS_ON_MTD` are internal boolean symbols used by source files and the Makefile to compile backend-specific code.

## Control Flow
Configuration starts with `ROMFS_FS`. If enabled, the backing-store choice appears. Selecting block support requires `BLOCK` and selects `BUFFER_HEAD` through `ROMFS_ON_BLOCK`. Selecting MTD support requires built-in MTD or compatible modular pairing and enables `ROMFS_ON_MTD`. Selecting both requires both dependency sets and enables both internal backend symbols.

## Dependencies
The file depends on the kernel `BLOCK` and `MTD` subsystems. The MTD choice carefully handles modular ROMFS by allowing `(ROMFS_FS=m && MTD)`, while direct built-in MTD support uses `MTD=y`. Block backend support indirectly requires buffer-head helpers.

## Integration Points
`Makefile` uses `CONFIG_ROMFS_FS`, `CONFIG_ROMFS_ON_MTD`, and `CONFIG_MMU` to select objects. `storage.c` uses `CONFIG_ROMFS_ON_MTD` and `CONFIG_ROMFS_ON_BLOCK` to compile the correct storage accessors. `mmap-nommu.c` is only useful when `ROMFS_ON_MTD` is enabled on NOMMU builds.

## Risks
Invalid dependency combinations would produce a filesystem with no usable storage backend, so `storage.c` also has a compile-time `#error` guard. MTD direct mapping is limited to NOMMU and directly addressable devices; enabling the option does not guarantee all MTD hardware supports mmap. Users may build ROMFS as a module, but it cannot serve as the root filesystem module for `/`.

## Test and Build Signals
Build signals include `ROMFS_FS=y/m`, each backing choice, and NOMMU/MMU variants. Expected object selection is `romfs.o` with `storage.o` and `super.o`, plus `mmap-nommu.o` only for NOMMU MTD builds. Configuration tests should verify block-only, MTD-only, and both-backend builds select the intended internal symbols.
