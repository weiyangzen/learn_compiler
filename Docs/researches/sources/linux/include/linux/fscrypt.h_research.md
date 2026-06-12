# Research: sources/linux/include/linux/fscrypt.h

## Purpose
`fscrypt.h` declares the per-file encryption interface used by filesystems that support encrypted contents, filenames, symlinks, policies, and key management.

## Important APIs/Data Structures
`struct fscrypt_str` and `struct fscrypt_name` represent plaintext/disk names and encrypted-name lookup state. `struct fscrypt_operations` lets a filesystem expose inode crypto-info location, context get/set, dummy policy, empty-directory checks, stable inode checks, and block-device enumeration. APIs cover dentry revalidation, encryption/decryption of pagecache blocks and in-place blocks, bounce pages, policy ioctls, keyring ioctls, new-inode setup, filename encryption and matching, bio decryption, zeroout, and VFS hooks such as prepare link/rename/lookup/readdir/setattr/symlink.

## Control Flow
Filesystems register ops in `sb->s_cop`, prepare lookups and inode creation through fscrypt hooks, set/read policies and keys through ioctls, then encrypt/decrypt contents and names during I/O and directory operations.

## Dependencies
It includes `linux/fs.h`, `linux/mm.h`, `linux/slab.h`, and UAPI fscrypt definitions, with large `CONFIG_FS_ENCRYPTION` fallback stubs.

## Integration Points
VFS dentries, inode lifecycle, filesystem xattrs/contexts, keyrings, block crypto, bio/pagecache I/O, and userspace fscrypt ioctls integrate here.

## Risks
No-key dentries must reject creates, renames, and links that require unavailable keys. Filesystems must honor alignment, context size, stable inode constraints, and subblock-data-unit limits.

## Test/Build Signals
Builds with and without `CONFIG_FS_ENCRYPTION`, encrypted directory operations, key add/remove, policy ioctls, filename lookup without keys, symlink handling, and encrypted I/O are required signals.
