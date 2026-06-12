# Research: sources/linux/fs/Makefile

## Purpose
Top-level Kbuild file selecting core VFS objects and filesystem subdirectories.

## Important APIs/data structures
The file defines a large `obj-y` core VFS object list, then conditionally adds helper objects and directories based on config symbols. Relevant to this work item are `obj-$(CONFIG_NETFS_SUPPORT) += netfs/`, `obj-$(CONFIG_ADFS_FS) += adfs/`, and binary-format objects controlled by `BINFMT_*` symbols.

## Control flow
Kbuild first links always-built VFS core files, then appends optional helpers, pseudo filesystems, binfmt loaders, and filesystem directories according to configuration. Comments mark ordering constraints, such as not adding filesystems before netfs and placing ext4 before ext2.

## Dependencies
Depends on Kbuild, top-level fs Kconfig symbols, and per-directory Makefiles such as `fs/adfs/Makefile` and `fs/9p/Makefile` when their directories are reached through selected config paths.

## Integration points
This is the build integration point for filesystem code, including ADFS and the helper infrastructure used by 9P through `NETFS_SUPPORT`.

## Risks
Object ordering affects link order and mount fallback behavior. Missing directory entries make configured filesystems unbuildable; stale entries produce build failures when sources are absent.

## Test/build signals
Signals are successful vmlinux/module link for selected filesystem configs and expected descent into filesystem subdirectories.
