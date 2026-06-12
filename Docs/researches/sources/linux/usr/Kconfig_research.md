# Research: sources/linux/usr/Kconfig

## Purpose
Kconfig definitions for initramfs/initrd source selection, ownership mapping, and decompressor support.

## Important APIs/data structures
Defines options such as `INITRAMFS_SOURCE`, `INITRAMFS_FORCE`, root UID/GID mapping, and `RD_*` decompressor toggles.

Observed top-level signals: `config INITRAMFS_SOURCE`, `config INITRAMFS_FORCE`, `config INITRAMFS_ROOT_UID`, `config INITRAMFS_ROOT_GID`, `config RD_GZIP`.

## Control flow
Kernel configuration selects whether to build an initramfs image and which compression/decompression paths are available.

## Dependencies
Depends on kconfig symbols for block initrd support, decompressor availability, and architecture/build choices.

## Integration points
Feeds `usr/Makefile` and the kernel image build so selected initramfs data is embedded or decompressor support is enabled.

## Risks
Incorrect source paths or UID/GID mapping break boot-time filesystem contents; compression settings must match bootloader/kernel expectations.

## Test/build signals
Run kernel configuration validation and build `usr/initramfs_data.o` with selected source/compression options.
