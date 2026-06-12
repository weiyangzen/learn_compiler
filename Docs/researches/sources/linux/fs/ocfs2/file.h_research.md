# Research: sources/linux/fs/ocfs2/file.h

## Purpose

`file.h` declares OCFS2 file and inode operation tables plus the file-level helpers used by allocation, truncate, setattr, atime, and space reservation paths. It is the public interface for OCFS2 regular-file and special-file behavior implemented in `file.c`.

## Important APIs/Data Structures

- `extern const struct file_operations` declarations expose normal and POSIX-lockless file and directory operation tables.
- `extern const struct inode_operations` declarations expose regular and special-file inode operation tables.
- `struct ocfs2_file_private` stores per-open-file state: directory seek cookie, file pointer, mutex, and flock lock resource.
- Allocation and size helpers include `ocfs2_add_inode_data`, `ocfs2_set_inode_size`, `ocfs2_simple_size_update`, `ocfs2_truncate_file`, `ocfs2_extend_no_holes`, and `ocfs2_zero_extend`.
- VFS-facing helpers include `ocfs2_setattr`, `ocfs2_getattr`, and `ocfs2_permission`.
- Space and refcount helpers include `ocfs2_change_file_space`, `ocfs2_check_range_for_refcount`, and `ocfs2_remove_inode_range`.

## Control Flow

This header has no complex executable flow. It defines which functions other OCFS2 modules can call. The only embedded behavior is structural: open paths allocate `ocfs2_file_private`, DLM glue initializes its `fp_flock`, and release paths free it.

## Dependencies

The declarations depend on Linux VFS types, JBD handle types, buffer heads, mount idmaps, and OCFS2 allocation/refcount/space-reservation types. Forward declarations avoid pulling full allocator definitions into every consumer.

## Integration Points

The operation tables are registered with inodes and files outside this header. DLM glue needs `struct ocfs2_file_private` to derive the superblock for file locks. Allocation, quota, reflink, ioctl, and inode code call the declared helpers for file size and extent changes.

## Risks

Changes to `struct ocfs2_file_private` affect DLM flock initialization and release. Changing function signatures has broad impact because many OCFS2 modules coordinate file size, allocation, and locking through these helpers. Callers must honor locking expectations documented in the implementation, especially around `ip_alloc_sem`, metadata locks, and transactions.

## Test/Build Signals

Build coverage should include all file operation table consumers and DLM glue. Runtime signals include successful open/release, flock, setattr, truncate, fallocate, read/write, and special-file permission behavior.
