# Research: sources/linux/fs/tracefs/internal.h

## Purpose
`internal.h` defines tracefs-private structures, flags, and cross-file prototypes shared by `tracefs/inode.c` and `tracefs/event_inode.c`.

## Important APIs/data structures
The flag enum defines `TRACEFS_EVENT_INODE`, `TRACEFS_GID_PERM_SET`, `TRACEFS_UID_PERM_SET`, and `TRACEFS_INSTANCE_INODE`. `struct tracefs_inode` wraps a VFS inode with a list node, flags, and private pointer. `struct eventfs_attr` caches saved mode/UID/GID. `struct eventfs_inode` stores eventfs directory metadata, child lists, entry table, name, cached entry attributes, callback data, saved attributes, kref, state flags, entry count, and stable inode number. `get_tracefs()` converts a VFS inode to `struct tracefs_inode`.

## Control flow
The header has no executable control flow. It defines the state layout used by tracefs inode allocation and eventfs lazy lookup/removal. Function declarations connect creation helpers from `inode.c` with eventfs code and expose eventfs remount/dentry hooks back to `inode.c`.

## Dependencies
The structures depend on VFS inode and dentry types, list/RCU primitives, krefs, kernel UID/GID types, and tracing event entry declarations from public tracefs headers.

## Integration points
`inode.c` allocates `struct tracefs_inode` objects and interprets flags for permission propagation and instance directories. `event_inode.c` stores `struct eventfs_inode` pointers in `tracefs_inode.private` and dentry `d_fsdata`. Both files use the declared creation and remount helpers.

## Risks
The layout assumes `init_once()` zeros fields after `vfs_inode`; adding fields before or after that boundary must preserve initialization semantics. `eventfs_inode` uses a union of list and RCU head, so code must not use list links after scheduling RCU free. Bitfield limits assume `nr_entries` fits in 30 bits.

## Test/build signals
Build signals include successful compilation of both tracefs objects. Runtime signals are correct permission remount behavior, eventfs dentry release, and absence of use-after-free in eventfs removal.
