# Research: sources/linux/fs/ecryptfs/super.c

## Purpose
This file defines eCryptfs superblock operations and inode allocation/destruction behavior. It bridges VFS superblock callbacks to eCryptfs private inode state and lower filesystem accounting.

## Important APIs/Data Structures
The central exported object is `ecryptfs_sops`. It installs `ecryptfs_alloc_inode`, `ecryptfs_destroy_inode`, `ecryptfs_free_inode`, `ecryptfs_statfs`, `ecryptfs_evict_inode`, and `ecryptfs_show_options`. It uses `struct ecryptfs_inode_info`, `struct ecryptfs_mount_crypt_stat`, and global auth-token list entries.

## Control Flow
Inode allocation pulls from `ecryptfs_inode_info_cache`, initializes the cryptographic state, lower-file mutex, lower-file reference count, and lower-file pointer, then returns the embedded VFS inode. Destruction asserts lower-file cleanup already happened and releases cryptographic state. Eviction truncates upper pages, clears the inode, and drops the lower inode reference. `statfs` delegates to the lower superblock and then overrides the filesystem type and name-length limit. `show_options` emits visible mount options from global auth tokens and cryptographic mount flags.

## Dependencies
The code depends on slab inode caches, fsstack helpers, seq_file output, lower dentry/superblock accessors, key/auth-token state, and eCryptfs crypt-stat lifecycle functions.

## Integration Points
`ecryptfs_sops` is installed on eCryptfs superblocks during mount setup elsewhere. The file participates in inode lifecycle for all eCryptfs inode types and exposes mount options to `/proc/mounts` and similar interfaces.

## Risks
Lifecycle correctness depends on all lower files being released before `destroy_inode`; the `BUG_ON(inode_info->lower_file)` is intentionally strict. `statfs` trusts lower filesystem callbacks and must preserve eCryptfs-specific name length constraints. Mount option display walks auth-token lists under a mutex and must avoid leaking unintended key material beyond signatures.

## Test/Build Signals
Signals include successful inode cache allocation, mount and unmount without lower-file leaks, `statfs` returning `ECRYPTFS_SUPER_MAGIC`, correct option strings for configured mount flags, and eviction dropping lower inode references.
