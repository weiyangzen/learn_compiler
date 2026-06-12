# Research: sources/linux/fs/efs/namei.c

## Purpose
This file implements pathname lookup for EFS directories and NFS export filehandle helpers.

## Important APIs/Data Structures
Important functions are `efs_lookup`, `efs_fh_to_dentry`, `efs_fh_to_parent`, and `efs_get_parent`. Static helpers include `efs_find_entry` and `efs_nfs_get_inode`. It parses `struct efs_dir`, `struct efs_dentry`, and `efs_ino_t` inode numbers.

## Control Flow
`efs_find_entry` scans each directory block using `efs_bmap` and `sb_bread`, validates directory block magic, walks slots, and compares name length and bytes. Lookup calls `efs_find_entry`, reads the target inode with `efs_iget` if found, and returns `d_splice_alias`. NFS helpers translate filehandles through `generic_fh_to_dentry` or `generic_fh_to_parent`, using `efs_nfs_get_inode` to validate inode and optional generation. `efs_get_parent` finds the `..` entry and returns an alias dentry for that inode.

## Dependencies
The file depends on buffer-head IO, EFS block mapping and inode loading, VFS dentry splicing, and exportfs generic helpers.

## Integration Points
Directory inode operations call `efs_lookup`. Superblock export operations call the NFS filehandle helpers and parent resolver.

## Risks
Malformed directory blocks can cause failed lookups or early termination. Name comparison is bytewise and depends on the on-disk directory not storing invalid offsets beyond the slot array. Generation validation only works if inode generations are populated meaningfully by the filesystem image.

## Test/Build Signals
Tests should cover lookup of existing and missing entries, nested directories, parent lookup through `..`, invalid directory magic, and NFS export filehandle round trips where supported.
