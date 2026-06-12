# Research: sources/linux/fs/tracefs/event_inode.c

## Purpose
`event_inode.c` implements eventfs, the dynamic tracefs subtree used for tracing event directories. It stores metadata for event files and directories, creates dentries and inodes lazily on lookup/readdir, preserves selected user-modified attributes, and removes event trees safely under SRCU.

## Important APIs/data structures
Important external functions include `eventfs_create_events_dir()`, `eventfs_create_dir()`, `eventfs_remove_dir()`, `eventfs_remove_events_dir()`, `eventfs_remount()`, `eventfs_d_release()`, `eventfs_remount_lock()`, and `eventfs_remount_unlock()`. Core data includes `struct eventfs_inode`, `struct eventfs_attr`, private `struct eventfs_root_inode`, `eventfs_mutex`, and `eventfs_srcu`. File and directory inode operations use `eventfs_set_attr()` and `eventfs_root_lookup()`.

## Control flow
Creation of the top `events` directory starts in `eventfs_create_events_dir()`, which calls tracefs creation helpers, allocates a root eventfs inode, creates a tracefs inode, records default ownership, marks the inode as `TRACEFS_EVENT_INODE`, and makes the dentry persistent. Subdirectories are metadata-only objects created by `eventfs_create_dir()` and linked under the parent list with RCU.

Lookup obtains the parent `eventfs_inode` from the tracefs inode private data, searches child directories first, then file entries. File entries call their `eventfs_entry` callback to obtain mode, private data, and file operations before creating the dentry. `eventfs_iterate()` emits file entries and child directories for readdir while holding SRCU and taking `eventfs_mutex` around mutable checks.

Removal recursively unlinks children with `list_del_rcu()`, marks inodes freed, drops dentry-held krefs, and frees after SRCU grace period. Remount updates clear saved UID/GID overrides so mount options propagate.

## Dependencies
The file depends on tracefs inode creation helpers, VFS dentries/inodes, fsnotify, security lockdown, krefs, SRCU, RCU lists, mutexes, and tracing-provided `struct eventfs_entry` callbacks.

## Integration points
`tracefs/inode.c` calls `eventfs_remount()` while applying mount options and uses `eventfs_d_release()` from dentry operations. Tracing event code uses the create/remove APIs to define event systems, events, and files.

## Risks
Callbacks run while internal locks are held and must not call back into tracefs/eventfs or deadlock. `is_freed` and dentry `d_fsdata` lifetime are subtle; stale dentries must revalidate false. Attribute persistence differs between directories and files, and remount must clear cached ownership correctly. Directory depth is assumed to stay within the tracing event hierarchy.

## Test/build signals
Signals include listing and looking up trace event files, creating/removing event directories under load, remounting tracefs with UID/GID changes, chmod/chown of event entries, stale dentry revalidation, and lockdep/SRCU diagnostics.
