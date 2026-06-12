# Research: sources/linux/fs/smb/server/vfs_cache.h

## Purpose
Defines KSMBD open-file, inode-cache, stream, lock, and file-table data structures plus their management APIs.

## Important APIs/Data Structures
Important structs are `ksmbd_lock`, `stream`, `ksmbd_inode`, `durable_owner`, `ksmbd_file`, and `ksmbd_file_table`. Constants define generic file rights, FID sentinel values, and file states `FP_NEW`, `FP_INITED`, `FP_CLOSED`. Inline helpers include `has_file_id`, `ksmbd_stream_fd`, and `set_ctx_actor`.

## Control Flow
The header documents the object model: sessions own a file table of volatile IDs, the server owns a global table for durable IDs, each `ksmbd_file` links to an inode cache record, and inode records track open files plus oplock state.

## Dependencies
Includes Linux file/fs/rwsem/spinlock/IDR/workqueue headers, local VFS declarations, and share config types.

## Integration Points
Included by VFS operations, SMB create/read/write/close handlers, oplock code, transport IPC, and session/tree teardown logic.

## Risks
The same `ksmbd_file` participates in multiple ownership domains: session IDR, global durable IDR, inode open list, oplock list, and connection stats. Misusing references or list membership can cause stale FIDs or use-after-free bugs.

## Test/Build Signals
Build signal comes from broad server inclusion. Runtime signals include stable FID allocation, stream detection, inode pending-delete behavior, durable reconnect metadata, and correct cleanup of lock/oplock lists.
