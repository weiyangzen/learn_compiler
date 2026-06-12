# Research: sources/linux/fs/efivarfs/super.c

## Purpose
This file implements efivarfs mount, superblock, dentry, filesystem registration, statfs, freeze/thaw resync, and EFI runtime write-state notifier behavior.

## Important APIs/Data Structures
Important objects include `efivarfs_ops`, `efivarfs_d_ops`, `efivarfs_context_ops`, and `efivarfs_type`. The file uses `struct efivarfs_fs_info`, `struct efivarfs_mount_opts`, `struct efivar_entry`, dentry operations with custom GUID case handling, and the EFI ops notifier chain.

## Control Flow
Mount context initialization checks EFI availability, allocates fs-private state, sets default uid/gid, and installs parse/get-tree callbacks. Fill-super configures block size, magic, dentry ops, root inode, readonly state based on firmware write support, notifier registration, and initial variable enumeration through `efivar_init`. Each firmware variable callback converts UTF-16 names to efivarfs filenames, skips the Linux random seed table, creates dentries, and sizes them from firmware. Freeze is a no-op; unfreeze rescans children, updates sizes, removes missing variables, and creates newly discovered variables. Kill-super unregisters the notifier, kills the anonymous superblock, and frees private state.

## Dependencies
The file depends on EFI runtime variable support, fs_context parsing, VFS simple/persistent dentries, notifier chains, statfs helpers, UCS-2 conversion via `vars.c`, and efivarfs inode/file operations.

## Integration Points
It registers the `efivarfs` filesystem and supplies the root of the per-mount variable namespace. It also reacts to EFI runtime write availability transitions by toggling `SB_RDONLY`.

## Risks
Dentry hashing compares GUIDs case-insensitively while preserving variable-name case; bugs here can create duplicate or unreachable variable files. Resync on thaw mutates dentries based on firmware state and must avoid stale inode sizes. Notifier cleanup must run before freeing fs-private state.

## Test/Build Signals
Tests should mount with `uid=` and `gid=`, verify statfs values from QueryVariableInfo when available, check GUID case-insensitive lookup, simulate readonly firmware support, exercise freeze/thaw resync, and unmount without notifier or inode leaks.
