# Research: sources/linux/fs/ceph/super.h

## Purpose
This header is the central CephFS client declaration point. It defines mount options, filesystem client state, inode/capability/dentry/file/snapshot data structures, key inline helpers, and cross-file function prototypes for the CephFS kernel client.

## Important APIs/Data Structures
- `struct ceph_mount_options` stores CephFS-specific mount flags and tunables.
- `struct ceph_fs_client` owns the superblock, libceph client, MDS client, mount state, workqueues, fscache/debugfs state, and async unlink conflict tracking.
- `struct ceph_inode_info` embeds `netfs_inode` and stores Ceph vino, caps, layouts, quotas, xattrs, snap realm/map state, writeback counters, and encryption metadata.
- `struct ceph_cap`, `struct ceph_cap_flush`, and `struct ceph_cap_snap` model MDS capabilities and dirty snapshot metadata.
- `struct ceph_inode_xattrs_info` and `struct ceph_inode_xattr` back xattr caching.
- `struct ceph_file_info`, `struct ceph_dir_file_info`, and `struct ceph_rw_context` describe open-file and readdir state.
- `struct ceph_snap_realm` defines the snapshot realm hierarchy used by `snap.c`.

## Control Flow
Most code includes this header to convert VFS objects to CephFS objects, test mount options, and access shared prototypes. Inline helpers map `inode` and `super_block` pointers to `ceph_inode_info`, `ceph_fs_client`, and `ceph_mds_client`; present inode numbers according to `ino32`; validate reserved inode ranges; track directory cache completeness; and queue inode work bits. The header also defines the contract boundaries among inode, caps, xattr, dir, file, quota, snap, export, lock, and debugfs modules.

## Dependencies
The header depends on many kernel subsystems: VFS, netfs, fscache, fscrypt, exportfs, security, POSIX ACLs, wait queues, workqueues, rb-trees/hashtables, libceph, OSD client types, and Ceph crypto definitions.

## Integration Points
Every CephFS implementation file uses this header as the shared ABI. `snap.c` consumes `ceph_snap_realm` and cap-snap declarations; `xattr.c` uses inode xattr and ACL/security context structures; `super.c` uses mount/client definitions and exports module-level caches; file, dir, inode, caps, quota, and MDS-client code meet through the prototypes declared here.

## Risks
Because this header exposes core state, changes can silently affect many modules. Locking comments are part of the contract: caps are protected by both inode and session locks, xattr trees by `i_ceph_lock`, snap realm topology by `snap_rwsem`, and directory completeness by atomic sequence pairs. The union of `i_snap_realm` and `i_snapid_map` depends on whether an inode is live or snapped. Mount option flags must stay synchronized with parser/show logic in `super.c`.

## Test/Build Signals
Build signals are broad: any structure layout or prototype mismatch breaks multiple CephFS objects. Runtime signals should include inode lookup/presentation, xattr cache operations, cap flushes, snap realm changes, directory readdir cache completeness, quota updates, and mount option behavior across optional ACL, security label, fscrypt, and fscache builds.
