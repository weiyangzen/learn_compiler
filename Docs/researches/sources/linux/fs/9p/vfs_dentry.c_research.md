# Research: sources/linux/fs/9p/vfs_dentry.c

## Purpose
Defines 9P dentry operations for cached and non-cached modes.

## Important APIs/data structures
Important objects are `v9fs_cached_dentry_operations` and `v9fs_dentry_operations`. Helpers include `v9fs_cached_dentry_delete`, `v9fs_dentry_release`, `__v9fs_lookup_revalidate`, `v9fs_lookup_revalidate`, and unalias rename-sem lock callbacks.

## Control flow
Release detaches all fids stored on the dentry and drops their references. Cached revalidation rejects RCU mode, refreshes invalid inode attributes through either dotl or legacy refresh helpers, invalidates dentries on ENOENT or persistent invalid flags, and otherwise reports valid. Cached mode also drops negative dentries. Unalias callbacks coordinate with the session rename semaphore.

## Dependencies
Depends on VFS dentry APIs, fid lookup/refcounting, 9P inode cache-validity flags, and refresh helpers from inode files.

## Integration points
`vfs_super.c` chooses cached or non-cached dentry ops based on cache mount mode, making this file central to metadata coherency and fid cleanup.

## Risks
Dentry fid lists are protected by `d_lock`; missing releases leak server fids. Revalidation must not sleep in RCU mode. Attribute invalidation behavior affects cache coherency with remote server changes.

## Test/build signals
Runtime signals include dentry revalidation under cache modes, negative dentry eviction, fid clunking on dentry release, and rename/unlink behavior without alias races.
