# Research: sources/linux/fs/pstore/inode.c

## Purpose
`inode.c` implements the pstore pseudo-filesystem. It presents persistent backend records as read-only files, supports unlink-as-erase, handles mount options, and coordinates record population with the active pstore backend.

## Important APIs/Data Structures
Important exported/internal APIs are `pstore_init_fs()`, `pstore_exit_fs()`, `pstore_get_records()`, `pstore_put_backend_records()`, and `pstore_mkfile()`. `struct pstore_private` links a dentry to a `struct pstore_record`; `records_list` tracks visible records; `pstore_sb` tracks the single mounted superblock. Ftrace records use `pstore_ftrace_seq_data` and seq operations.

## Control Flow
Mount initialization creates a single superblock, sets `kmsg_bytes`, builds the root directory, stores `pstore_sb`, and calls `pstore_get_records()`. Backend records are converted to files by `pstore_mkfile()`, which prevents duplicate type/id/backend entries, creates an inode and dentry, sets timestamps, and links private state into `records_list`. Reads use seq formatting for ftrace records and `simple_read_from_buffer()` for other record types. Unlink removes the record from `records_list`, calls the backend `erase()` under its read mutex, and unlinks the file.

## Dependencies
The file depends on ramfs/simplefs helpers, fs_context parsing, seq_file, pstore core declarations in `internal.h`, and global backend state `psinfo`.

## Integration Points
`platform.c` calls `pstore_get_records()` and `pstore_put_backend_records()` during backend registration/unregistration. Backend `read()` callbacks allocate records consumed here; backend `erase()` callbacks are invoked on unlink. Mount reconfiguration updates `kmsg_bytes` through `pstore_set_kmsg_bytes()`.

## Risks
The single-superblock global state requires careful locking with `pstore_sb_lock` and `records_list_lock`. Duplicate detection must include backend identity to avoid hiding records. Unlink races are controlled by removing from `records_list` before backend erasure, but backend failures still affect user-visible deletion semantics.

## Test/Build Signals
Build signals include successful registration of filesystem type `pstore` and sysfs mount point creation. Runtime signals include mountable `/sys/fs/pstore`, file names like `dmesg-<backend>-<id>`, readable ftrace seq output, mount option display for nondefault `kmsg_bytes`, and unlink invoking backend erasure.
