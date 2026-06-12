# Research: sources/linux/fs/overlayfs/Kconfig

## Purpose

This file defines the kernel configuration options for overlayfs. It controls whether overlayfs is built and which advanced features are enabled by default, including redirects, indexing, NFS export, xino inode mapping, metadata-only copy-up, and extra debug checks.

## Important APIs/Data Structures

- `config OVERLAY_FS` is the main tristate that selects `FS_STACK` and `EXPORTFS`.
- `OVERLAY_FS_REDIRECT_DIR` controls default use of redirect xattrs for directory renames.
- `OVERLAY_FS_REDIRECT_ALWAYS_FOLLOW` controls whether redirects are followed even when redirect support is otherwise disabled.
- `OVERLAY_FS_INDEX` controls default use of the index directory for lower-to-upper inode mapping.
- `OVERLAY_FS_NFS_EXPORT` depends on overlayfs indexing and excludes metacopy by dependency.
- `OVERLAY_FS_XINO_AUTO` enables automatic high-bit inode number mapping on 64-bit builds.
- `OVERLAY_FS_METACOPY` enables metadata-only copy-up by default and selects redirect-dir support.
- `OVERLAY_FS_DEBUG` enables extra debug checks.

## Control Flow

Kconfig does not contain runtime control flow. Its dependency graph influences which overlayfs code paths and defaults are compiled or selected. Some options are defaults for runtime module or mount options rather than hard requirements; help text repeatedly notes that per-module or per-mount options can override defaults.

## Dependencies

The main option selects kernel stackable filesystem support and exportfs support. NFS export depends on both overlayfs and index support, and is incompatible with metacopy in this configuration. Xino auto depends on 64-bit builds. Metacopy selects redirect-dir support because metadata-only copy-up relies on redirect-related metadata.

## Integration Points

The implementation files in this group expose code paths controlled by these options: `copy_up.c` contains metacopy and index-related copy-up behavior, `dir.c` uses redirect behavior during rename, `export.c` implements NFS export file handles, `inode.c` contains xino/stat mapping and debug-sensitive inode behavior, and `Makefile` builds the overlayfs object when `CONFIG_OVERLAY_FS` is enabled.

## Risks

Several options are explicitly not backward compatible with older kernels that do not understand the corresponding on-disk xattrs or index structures. NFS export can add overhead because it requires fuller indexing and mount-time verification. Redirect following has security/backward-compatibility tradeoffs. Xino mapping can expose 64-bit inode numbers that may surprise applications expecting 32-bit inode values.

## Test/Build Signals

Build signals include menuconfig visibility and successful compilation with combinations allowed by dependencies. Runtime signals include mount defaults matching selected options, redirect-dir rename behavior, index creation and hardlink preservation, NFS export decode behavior when enabled, xino stat inode mapping on 64-bit systems, metacopy behavior on metadata-only changes, and debug checks under `OVERLAY_FS_DEBUG`.
