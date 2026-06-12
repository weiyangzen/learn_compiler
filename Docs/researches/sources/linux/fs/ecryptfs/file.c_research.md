# Research: sources/linux/fs/ecryptfs/file.c

## Purpose

`file.c` implements eCryptfs file and directory file operations. It opens lower files, initializes or reads crypto metadata for regular files, delegates read/write/mmap/fsync/ioctl operations to generic or lower VFS helpers, decrypts directory entry names, and releases per-file private state.

## Important APIs/Data Structures

- `ecryptfs_main_fops` is the operation table for regular files.
- `ecryptfs_dir_fops` is the operation table for directories.
- `struct ecryptfs_file_info` stores the lower `struct file *` in upper `file->private_data`.
- `ecryptfs_open()` allocates file private data, obtains the shared lower file for the inode, rejects write opens on read-only lower files, and calls `read_or_initialize_metadata()`.
- `ecryptfs_dir_open()` directly opens the lower directory file for directory iteration.
- `ecryptfs_readdir()` wraps lower `iterate_dir()` and uses `ecryptfs_decode_and_decrypt_filename()` in its filldir callback.

## Control Flow

Regular open first allocates `ecryptfs_file_info`, applies a default encrypted policy flag if the inode has no policy yet, increments/initializes the inode-level lower-file reference through `ecryptfs_get_lower_file()`, and binds that lower file to the upper `file`. It then reads existing metadata; if metadata is absent and plaintext passthrough is enabled, it marks the file as unencrypted; if metadata is absent on an empty lower file and xattr metadata is not required, it initializes a new encrypted eCryptfs file.

Directory open allocates private data and opens the lower directory with the current credentials. Directory iteration feeds lower names through the filename decode/decrypt path, masks likely plaintext lower names that return `-EINVAL`, and updates upper atime when entries are emitted or the directory is empty.

Read and splice-read use generic filemap operations, then touch lower atime. Write uses `generic_file_write_iter()`, relying on address-space operations outside this file for encryption. Flush waits on the upper mapping before calling lower flush. Fsync waits on the upper file and then fsyncs the lower file. Selected ioctls are forwarded to the lower file and upper attributes are copied afterward.

## Dependencies

This file depends on VFS file APIs, directory iteration, lower file references managed by `main.c`, metadata and filename helpers from `crypto.c`, lower-object accessors from `ecryptfs_kernel.h`, and fsstack attribute-copy helpers. It also relies on eCryptfs address-space operations declared in the header for actual encrypted writeback.

## Integration Points

`inode.c` assigns `ecryptfs_main_fops` or `ecryptfs_dir_fops` during inode setup. `main.c` provides `ecryptfs_get_lower_file()` and `ecryptfs_put_lower_file()`. `crypto.c` provides metadata and filename handling. Lower files opened here are the handles used by lower read/write helpers elsewhere in the filesystem.

## Risks

The regular-open failure path calls `ecryptfs_put_lower_file(inode)` twice under `out_put`, which is a notable local risk in this snapshot because only one successful get is apparent in this function. Metadata fallback controls whether a file is considered encrypted or plaintext, so incorrect mount options can make open fail with `-EIO` or expose plaintext passthrough semantics. Directory iteration deliberately masks `-EINVAL` filename decode errors to tolerate plaintext lower names, which can hide malformed encrypted names.

## Test/Build Signals

Build signals include operation-table compatibility with current file APIs and successful references to generic read/write, splice, ioctl, mmap, and compat ioctl helpers. Runtime tests should cover regular open of new and existing encrypted files, plaintext passthrough open, read/write/fsync, mmap rejection when lower cannot mmap, directory listing with encrypted and plaintext lower names, ioctl forwarding for flags/version/FITRIM, and release paths under repeated opens.
