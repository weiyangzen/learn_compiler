# Research: sources/linux/fs/smb/server/vfs_cache.c

## Purpose
Manages KSMBD open-file state: per-session volatile FIDs, global durable/persistent IDs, inode-level open lists, pending-delete flags, oplock associations, byte-range lock cleanup, durable handle preservation, durable scavenging, and reconnect validation.

## Important APIs/Data Structures
Uses global `ksmbd_file_table global_ft`, inode hash table, `struct ksmbd_inode`, `struct ksmbd_file`, and slab cache `filp_cache`. Exported APIs include file table init/destroy, open/close/lookup/put, durable lookup/reopen, inode status/delete flags, tree/session close, global table lifecycle, durable scavenger control, and durable owner comparison.

## Control Flow
Opening allocates a `ksmbd_file`, refs the connection, obtains or creates an inode record, and publishes a volatile ID. Closing marks state, removes IDR entries, unlinks inode lists, closes oplocks/locks, handles delete-on-close, drops file and connection refs, and frees the object. Session teardown can preserve reconnectable durable handles by detaching connection/tree state and leaving a global durable ID for the scavenger.

## Dependencies
Depends on Linux IDR, file locks, slab/vmalloc/kthread/freezer primitives, oplock code, VFS helpers, connection/session/tree/user management, SMB2 lease constants, and procfs reporting when enabled.

## Integration Points
SMB create/open returns IDs from this layer; every later SMB command resolves FIDs here. VFS share-mode checks use inode open lists. Durable reconnect and session teardown depend on global table lookups.

## Risks
Reference counting and IDR publication are concurrency-critical, especially FP_NEW/FP_INITED transitions, teardown races, and durable scavenger interactions. Pending delete must stay synchronized with final inode close.

## Test/Build Signals
Tests should cover FID lookup/close, duplicate close, tree/session disconnect, delete-on-close, durable preservation and timeout scavenging, reconnect owner/name validation, connection open-file stats, and proc `files` output when enabled.
