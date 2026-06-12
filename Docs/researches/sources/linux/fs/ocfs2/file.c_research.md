# Research: sources/linux/fs/ocfs2/file.c

## Purpose

`file.c` implements OCFS2 VFS file and directory operations. It handles open/release state, fsync, atime updates, inode size changes, allocation extension, truncate, hole punching, fallocate, write preparation, direct and buffered read/write, splice reads, llseek including data/hole seeking, reflink remap, inode operations, and file operation tables.

## Important APIs/Data Structures

- `struct ocfs2_file_private` is allocated per open file and carries a directory seek cookie, the `struct file *`, a mutex, and a per-file flock lock resource.
- Public helpers include `ocfs2_set_inode_size`, `ocfs2_simple_size_update`, `ocfs2_truncate_file`, `ocfs2_add_inode_data`, `ocfs2_extend_no_holes`, `ocfs2_zero_extend`, `ocfs2_setattr`, `ocfs2_getattr`, `ocfs2_permission`, `ocfs2_change_file_space`, `ocfs2_check_range_for_refcount`, and `ocfs2_remove_inode_range`.
- Exported operation tables include `ocfs2_file_iops`, `ocfs2_special_file_iops`, `ocfs2_fops`, `ocfs2_dops`, `ocfs2_fops_no_plocks`, and `ocfs2_dops_no_plocks`.
- Internal control helpers include `ocfs2_prepare_inode_for_write`, `ocfs2_extend_allocation`, `ocfs2_orphan_for_truncate`, `__ocfs2_change_file_space`, and `ocfs2_remap_file_range`.

## Control Flow

Open initializes quotas for write opens, checks whether the inode was deleted, tracks direct-open state and open count under `ip_lock`, and installs file-private state. Release decrements open count, clears direct-open state when the last opener exits, and drops the file flock lock resource.

Size-changing setattr takes VFS and OCFS2 locks in a careful order: wait for direct I/O, take the rw cluster lock, take the metadata lock through the recursive-lock tracker, validate new size, then either truncate or extend. Truncate handles inline-data truncation separately; extent-backed truncation zeroes partial clusters, updates size under transaction, truncates page cache, commits allocation removal, and may remove refcount tree state. Extension may convert inline data, allocate clusters for non-sparse files, zero new ranges, and finally update disk inode size.

Write iteration locks the inode, takes an OCFS2 rw lock according to direct/buffered/coherency/append mode, optionally forces a metadata EX lock for full-coherency direct I/O, runs generic write checks, prepares the inode for suid stripping and refcount CoW, performs generic write, and manages async direct-I/O lock handoff. Read iteration uses rw locks for direct I/O and takes/drops metadata locks to refresh inode size and possibly atime before calling generic read.

Fallocate and legacy space-reservation ioctls route through `__ocfs2_change_file_space`, which normalizes ranges, checks permissions, strips suid/sgid, takes allocation semaphores, allocates unwritten extents or removes inode ranges, optionally updates size, and marks inode timestamps dirty. Reflink remap locks both files, prepares generic remap constraints, serializes allocation maps, invalidates destination cache pages, remaps blocks, truncates extent maps, and updates the destination inode size.

## Dependencies

This file depends heavily on Linux VFS, quota, filemap, direct I/O, folio/page-cache, fallocate, splice, and file locking APIs. OCFS2 dependencies include DLM glue, extent mapping, allocation trees, journaling, truncate logs, inline data, refcount/reflink, xattrs, ACLs, quota, ioctl support, mmap preparation, and buffer-head I/O.

## Integration Points

- VFS calls enter through the file and inode operation tables.
- `dlmglue.c` provides cluster locks for metadata, rw exclusion, open state, flock, and NFS synchronization.
- `extent_map.c` supplies overwrite detection, refcount range scanning, data/hole seeking, and fiemap.
- Refcount tree code handles CoW and reflink remap.
- Journal and quota code provide transactions and quota accounting for allocation and ownership changes.
- Inline data, xattr, ACL, and mmap modules provide specialized file behavior.

## Risks

The highest risks are lock ordering, partial failure recovery, and cross-node cache coherency. Size changes must coordinate inode locks, rw locks, direct-I/O waits, allocation semaphores, transactions, page-cache invalidation, and truncate logs. Nonblocking I/O must return `-EAGAIN` without blocking on locks. Refcounted extents require CoW before partial zeroing or writes. Async direct I/O can complete after the initiating function returns, so rw lock handoff through IOCB state must remain correct. Inline-data and sparse/non-sparse allocation paths have distinct invariants.

## Test/Build Signals

Build signals include successful compilation with quota, ACL, xattr, reflink/refcount, compat ioctl, and file locking configurations. Runtime signals include concurrent read/write/truncate across nodes, direct and buffered I/O coherency, fallocate and punch-hole behavior, reflink remap correctness, atime updates, chmod/chown quota transfers, fsync durability, `SEEK_DATA`/`SEEK_HOLE`, no leaked file-private lock resources, and correct no-plock operation tables under localflocks or stacks without POSIX lock support.
