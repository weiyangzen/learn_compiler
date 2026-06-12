# Research: sources/linux/fs/ntfs3/file.c

## Purpose

`file.c` implements NTFS3 regular-file VFS operations: open, read, write, splice, mmap setup, fallocate, truncate/extend through setattr, fiemap, llseek, fsync, and file ioctls. It bridges generic Linux VFS/iomap helpers with NTFS-specific metadata such as valid data length, resident/nonresident data attributes, compression/sparse flags, delayed allocation runs, and volume dirty/shutdown state.

The file deliberately rejects unsupported NTFS states for normal file I/O. Encrypted and deduplicated files are blocked, external compressed files require `CONFIG_NTFS3_LZX_XPRESS` for reads and are decompressed before writable opens, and native compressed files use a special frame writer instead of normal iomap writes.

## Important APIs/Data Structures

- `ntfs_file_inode_operations` exports `getattr`, `setattr`, `listxattr`, ACL hooks, and `fiemap`.
- `ntfs_file_operations` exports `llseek`, `read_iter`, `write_iter`, ioctls, splice hooks, `mmap_prepare`, `open`, `fsync`, `fallocate`, `release`, and lease support.
- `struct ntfs_inode` is the central NTFS state holder. This file uses `ni->i_valid`, `ni->std_fa`, `ni->file.run`, `ni->file.run_da`, `ni->file.run_lock`, compression/sparse flags, and the embedded MFT inode state.
- `struct ntfs_sb_info` supplies mount options, block/cluster sizing, the backing block device, dirty-state helpers, and the cluster allocation bitmap.
- `ntfs_iomap_ops` and `ntfs_iomap_folio_ops` are the local integration points for buffered I/O, direct I/O, zeroing, fiemap, and writeback.
- `NTFS3_IOC_SHUTDOWN` is a local ioctl that freezes the block device briefly, sets `NTFS_FLAGS_SHUTDOWN_BIT`, and rejects later operations through `ntfs3_forced_shutdown`.

## Control Flow

Read paths first run `check_read_restriction`, then route to compressed, buffered, or direct I/O behavior. `ntfs_file_read_iter` disables direct I/O for compressed files, falls back to generic buffered reads if alignment is not compatible with `ntfs_should_use_dio`, and otherwise uses `iomap_dio_rw`. Direct reads crossing `ni->i_valid` force wait semantics and zero the part beyond valid data. Sparse resident/delalloc cases force delayed allocation materialization with `ni_allocate_da_blocks`.

Write paths are serialized with `inode_lock`. `ntfs_file_write_iter` runs restriction checks, generic write checks, `file_modified`, rejects unexpected external-compression flags, extends size/valid ranges through `ntfs_extend`, then dispatches to `ntfs_compress_write`, buffered iomap write, or direct iomap write. Partial direct-write fallback uses buffered I/O for the remainder, writes it back, and invalidates the affected cache pages to preserve direct-I/O semantics.

Size changes go through `ntfs_setattr`, `ntfs_extend`, and `ntfs_truncate`. Extending marks the NTFS volume dirty, calls `ntfs_set_size`, optionally zeroes the gap from valid size to the write position, updates timestamps, and honors synchronous inodes. Truncation calls `truncate_setsize`, locks the NTFS inode and runlist, resizes the data attribute with `attr_set_size_ex`, adjusts `i_valid`, updates archive/timestamps, and either marks dirty or synchronously writes the inode.

`ntfs_fallocate` implements punch-hole, collapse-range, insert-range, and preallocation. Hole punching is only supported for sparse or compressed files and has special handling for unaligned frames: zero head/tail fragments with iomap and deallocate only aligned ranges. Collapse/insert write back and invalidate page cache before metadata shifts. Plain preallocation may force resident data nonresident, perform ENOSPC prechecks, expand size, allocate sparse extents, update valid size, and optionally restore `i_size` for `KEEP_SIZE`.

Compressed native writes use `ntfs_compress_write`. It works frame by frame, obtains locked pages for an LZNT frame, reads incomplete frames when needed, copies user data into the frame pages, and calls `ni_write_frame` to compress and persist the frame. Gaps between valid data and the write position are zero-filled frame-wise first.

Memory mapping is prepared by `ntfs_file_mmap_prepare`. It rejects bad, encrypted, deduplicated, and writable compressed mappings. Writable sparse mappings allocate clusters over the mapped range and extend initialized size before delegating to `generic_file_mmap_prepare`; writable mappings use custom VM close handling to advance `i_valid` when the mapping closes.

## Dependencies

This file depends heavily on NTFS3 internal helpers declared through `ntfs.h` and `ntfs_fs.h`: `ntfs_set_size`, `attr_set_size_ex`, `attr_data_get_block`, `attr_punch_hole`, `attr_collapse_range`, `attr_insert_range`, `attr_force_nonresident`, `ni_read_frame`, `ni_write_frame`, `ni_decompress_file`, `ni_allocate_da_blocks`, `ni_seek_data_or_hole`, `ni_write_parents`, `ntfs_trim_fs`, `ntfs_set_label`, `ntfs_update_mftmirr`, ACL/xattr helpers, and dirty-state helpers.

Kernel dependencies include VFS locking and inode APIs, iomap buffered/direct I/O, folios and page cache helpers, splice helpers, fiemap, fallocate mode definitions, block-device discard/flush/freeze APIs, user-copy helpers, and capability checks.

## Integration Points

- VFS operation tables make this file the entry point for regular-file syscalls.
- Iomap is the main data I/O abstraction for normal and sparse files.
- `frecord.c` supplies compressed-frame and delayed-allocation helpers used here (`ni_read_frame`, `ni_write_frame`, `ni_decompress_file`, `ni_allocate_da_blocks`, `ni_seek_data_or_hole`, `ni_write_parents`).
- Attribute management code supplies resizing, allocation, hole punching, and range shift operations.
- Superblock dirty/replay state is updated on mutating operations and cleared during successful fsync.
- Mmap VM close updates `ni->i_valid`, connecting page-cache writes back to NTFS valid-data metadata.
- ioctl handling connects user-visible label, trim, and forced-shutdown operations to NTFS superblock state.

## Risks

- `i_size`, `ni->i_valid`, resident/nonresident conversion, and page-cache state must remain synchronized. Errors in extend/truncate/fallocate can expose stale data or leave inconsistent valid size.
- Direct I/O must be rejected or downgraded when alignment, compression, or delayed allocation make it unsafe.
- Native compression writes are frame-based and lock multiple pages; partial frame reads, user-copy failures, and page-cache state transitions are sensitive.
- Hole punching for compressed/sparse files has alignment-specific behavior; incorrect frame-size handling can deallocate too much or fail to zero unaligned fragments.
- Writable mmap of sparse files preallocates clusters up front and returns `-EAGAIN` if it cannot acquire the inode lock. Callers must tolerate retry behavior.
- Forced shutdown is intentionally sticky and makes subsequent operations fail with `-EIO`; missing checks in new code would violate that model.

## Test/Build Signals

- Build coverage should include `CONFIG_NTFS3_FS`; read support for WOF/LZX/XPRESS paths depends on `CONFIG_NTFS3_LZX_XPRESS`.
- Relevant runtime signals include xfstests for generic reads/writes, direct I/O alignment, mmap writes, fallocate punch/collapse/insert, fiemap, fsync, truncate extension, sparse files, and compressed files.
- Edge tests should cover resident-to-nonresident conversion, delayed allocation followed by direct I/O or release, writes past valid size, `O_DIRECT` rejection for compressed/encrypted files, and forced shutdown ioctl behavior.
- Fsync testing should confirm inode data, parent directory duplicate metadata, MFT mirror updates, block-device flush, and dirty-state clearing.
