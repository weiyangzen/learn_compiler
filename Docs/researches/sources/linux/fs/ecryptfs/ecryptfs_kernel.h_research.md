# Research: sources/linux/fs/ecryptfs/ecryptfs_kernel.h

## Purpose

`ecryptfs_kernel.h` is the internal contract for the eCryptfs implementation. It defines constants, private per-object structures, inline accessors, feature flags, operation-table declarations, cache globals, and cross-file function prototypes used by the eCryptfs source files.

## Important APIs/Data Structures

- `struct ecryptfs_crypt_stat` stores per-inode crypto policy and runtime state: flags, file version, IV and metadata sizes, cipher name, FEK, root IV, skcipher handle, key signatures, and locking.
- `struct ecryptfs_mount_crypt_stat` stores mount-wide crypto policy: global auth-token list, default ciphers/key sizes, FNEK signature, and mount flags.
- `struct ecryptfs_inode_info`, `struct ecryptfs_file_info`, and `struct ecryptfs_sb_info` wrap VFS inode/file/superblock state with lower-object pointers.
- `struct ecryptfs_msg_ctx` and `struct ecryptfs_daemon` define the optional userspace messaging channel.
- Packet and filename constants define eCryptfs header, OpenPGP-inspired packet tags, metadata xattr name, encrypted filename prefixes, and versioning bits.
- Inline helpers map upper objects to lower objects: `ecryptfs_inode_to_lower()`, `ecryptfs_dentry_to_lower()`, `ecryptfs_file_to_lower()`, `ecryptfs_lower_path()`, and related setters.

## Control Flow

This header does not execute a flow by itself, but it shapes most flows. Mount setup fills `ecryptfs_sb_info` and `ecryptfs_mount_crypt_stat`. Lookup creates `ecryptfs_inode_info` and stores lower dentries in `d_fsdata`. File open stores an `ecryptfs_file_info` and uses the inode's lower-file reference. Crypto paths read and update `ecryptfs_crypt_stat`. Messaging paths allocate `ecryptfs_msg_ctx` entries and queue them to a per-euid `ecryptfs_daemon`.

Conditional compilation controls messaging behavior: when `CONFIG_ECRYPT_FS_MESSAGING` is disabled, messaging init/release are no-ops and send/wait fail with connection/message errors.

## Dependencies

The header pulls in crypto, key, filesystem, scatterlist, namespace, backing-device, and public eCryptfs UAPI declarations. It therefore couples eCryptfs internals to Linux VFS APIs, kernel keyrings, skcipher, MD5, xattrs, fs stacking helpers, and optional encrypted-key support.

## Integration Points

Every listed source includes this header. It exports VFS operation tables implemented by `file.c`, `inode.c`, and `dentry.c`; crypto and key helpers implemented by `crypto.c` and `keystore.c`; kthread helpers from `kthread.c`; messaging helpers from `messaging.c`; and global module parameters/cache pointers from `main.c`.

## Risks

Because this header centralizes flags and inline object mapping, mismatches here can break many files at once. Private lower-object pointers rely on correct lifetime management in callers. Several constants encode on-disk and filename formats, so changing them would break compatibility. The listed snapshot has duplicate declarations for `ecryptfs_init_crypt_ctx()`, which is harmless as an identical prototype but signals local source duplication.

## Test/Build Signals

The main build signal is full eCryptfs compilation: this header must be compatible with current VFS, xattr, keyring, and crypto prototypes. Runtime signals include mount/unmount, lookup, read/write, xattr metadata, filename encryption, and optional messaging. ABI-sensitive tests should verify older header metadata, version mask reporting, encrypted filename prefixes, and key packet parsing still match expected constants.
