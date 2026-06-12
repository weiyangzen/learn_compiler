# Research: sources/linux/fs/ext4/crypto.c

## Purpose
This file connects ext4 to the fscrypt framework. It prepares encrypted filenames for lookup and directory operations, manages the legacy encryption password salt ioctl, reads and writes encryption context xattrs, and publishes `ext4_cryptops`.

## Important APIs and Data Structures
- `ext4_fname_setup_filename()`, `ext4_fname_prepare_lookup()`, and `ext4_fname_free_filename()` wrap fscrypt filename setup and ext4 casefold filename preparation.
- `ext4_ioctl_get_encryption_pwsalt()` returns or lazily initializes the superblock encryption password salt.
- `ext4_get_context()` and `ext4_set_context()` read/write the encryption context xattr.
- `ext4_cryptops` supplies fscrypt callbacks and ext4-specific capabilities, including inode crypto-info offset, bounce-page requirement, 32-bit inode support, subblock data-unit support, context operations, dummy policy lookup, empty-dir check, and stable-inode check.

## Control Flow
Filename setup calls fscrypt to transform user names into disk names, copies the fscrypt result into `struct ext4_filename`, and then prepares case-insensitive comparison data. Freeing reverses both fscrypt and casefold allocations. The password-salt ioctl requires the encrypt feature, starts a journal transaction if the salt is zero, gains write access to the superblock buffer, generates a UUID, updates the superblock checksum, dirties metadata, stops the journal, and copies the salt to userspace.

Setting an encryption context rejects root-directory encryption, incompatible DAX state, and inline-data conflicts. For new inodes with an existing journal handle, it writes the context with `XATTR_CREATE` inside the caller's transaction. For existing inodes, it initializes quotas, computes xattr credits, starts its own transaction, writes the xattr, marks inode encryption flags and inode metadata dirty, and retries allocation-related ENOSPC when appropriate.

## Dependencies
The file depends on fscrypt APIs, ext4 xattr APIs, ext4 journaling, quota initialization, UUID generation, userspace copy helpers, DAX/inode flag helpers, inline-data conversion, and superblock checksum handling.

## Integration Points
The ext4 superblock installs `ext4_cryptops` into fscrypt integration. Directory and namei code use the filename helpers during lookup, create, and readdir. The ioctl path exposes the legacy password salt to userspace. Encryption context storage uses the ext4 xattr subsystem and journal credit accounting.

## Risks
Encryption context updates must be atomic with inode flag changes or an inode could be marked inconsistently. Root-directory and DAX restrictions are semantic compatibility rules and should not regress. The salt initialization path modifies the superblock and must handle journal and userspace-copy failures precisely.

## Test and Build Signals
Build with `CONFIG_FS_ENCRYPTION`. Runtime tests include creating encrypted directories, lookup and readdir of encrypted names with and without casefolding, setting encryption policies on existing and new directories, validating DAX rejection, calling the password-salt ioctl, and replaying journaled context updates after crash simulation.
