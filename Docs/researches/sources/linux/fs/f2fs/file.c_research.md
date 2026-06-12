# Research: sources/linux/fs/f2fs/file.c

## Purpose

`file.c` implements F2FS regular-file VFS behavior: mmap faults, fsync, llseek, open/release/flush, truncate and fallocate-style space changes, ioctl handling, direct and buffered read/write iteration, file attributes, compression controls, pinning controls, GC/resize user entry points, and stat/setattr integration. It is the main bridge between Linux VFS file operations and F2FS block, node, segment, encryption, verity, quota, compression, and garbage-collection machinery.

## Important APIs and Data Structures

- `f2fs_file_operations` wires VFS file methods to `f2fs_llseek`, `f2fs_file_read_iter`, `f2fs_file_write_iter`, `f2fs_file_open`, `f2fs_release_file`, `f2fs_file_mmap_prepare`, `f2fs_file_flush`, `f2fs_sync_file`, `f2fs_fallocate`, `f2fs_ioctl`, compat ioctl, splice, fadvise, and lease handling.
- `f2fs_file_inode_operations` provides regular-file inode operations: `f2fs_getattr`, `f2fs_setattr`, ACL hooks, `f2fs_fiemap`, and file attribute get/set.
- `f2fs_file_vm_ops` handles mmap page faults through `f2fs_filemap_fault`, `filemap_map_pages`, and `f2fs_vm_page_mkwrite`.
- `struct f2fs_gc_control` appears in file ioctl paths that trigger GC, GC ranges, flush-device movement, and defragmentation.
- `struct dnode_of_data`, `struct f2fs_map_blocks`, `struct f2fs_io_info`, file attribute flag masks, compression option structs, move/defrag/range ioctl structs, and quota/project-id helpers are central to the file-level operations.
- Public helpers exported to the rest of F2FS include `f2fs_sync_file`, `f2fs_truncate_data_blocks_range`, `f2fs_do_truncate_blocks`, `f2fs_truncate_blocks`, `f2fs_truncate`, `f2fs_transfer_project_quota`, `f2fs_fileattr_get`, `f2fs_pin_file_control`, and `f2fs_precache_extents`.

## Control Flow

- mmap write faults enter `f2fs_vm_page_mkwrite`, reject immutable/large-folio write cases, check checkpoint readiness, convert inline data if needed, optionally allocate or validate a data block, wait for writeback and GC writeback, zero post-EOF bytes, then dirty the folio and update I/O accounting.
- fsync enters `f2fs_sync_file`, which delegates to the internal sync path after checkpoint-error screening. The sync path decides whether roll-forward logging is sufficient or whether a checkpoint is needed based on inode type, compression, hard links, wrong parent inode, space for roll-forward, and related state.
- seeking uses `f2fs_llseek`; `SEEK_DATA` and `SEEK_HOLE` scan dnodes via `f2fs_seek_block`, treating inline data, dirty `NEW_ADDR` cache entries, valid data block addresses, null holes, and compressed clusters specially.
- open runs fscrypt, compression-backend, large-folio write, fsverity, quota, and delayed preallocation cleanup checks before setting NOWAIT and direct-I/O capability flags and incrementing open count.
- truncation starts at `f2fs_truncate`, converts inline data when necessary, calls `f2fs_truncate_blocks`, and reaches `f2fs_truncate_data_blocks_range` to clear node block addresses, invalidate contiguous physical block runs, update extent caches, compression block counters, valid block counts, and timestamps.
- reads select direct I/O through `f2fs_should_use_dio` unless encryption, verity, compression, inline read, multi-device alignment, zoned write constraints, or checkpoint-disable force buffered I/O. Direct reads use iomap and maintain `F2FS_DIO_READ`; buffered reads use `filemap_read`.
- writes acquire inode serialization, reject pinned-file hole writes, run generic write checks, select DIO or buffered mode, optionally preallocate blocks, execute DIO through iomap or buffered writes through `generic_perform_write`, clean unused preallocation, and flush page cache when O_DIRECT fell back to buffered I/O.
- ioctl dispatch is centralized in `__f2fs_ioctl`, covering version, atomic write lifecycle, shutdown, trim, encryption keys and policies, GC, checkpoint, defrag, move range, flush device, features, pin file, extent precache, resize, verity, fslabel, compression block accounting, secure trim, compression options, full-file compression/decompression, device alias, and I/O priority.
- setattr handles size changes by checking compression/device-alias/pinned alignment constraints, converting inline data for growth past inline capacity, waiting for DIO before shrink, invalidating page cache, truncating blocks, updating size/times, transferring quota under F2FS operation locks, and dirtying the inode.

## Dependencies

- Internal F2FS headers: `f2fs.h`, `node.h`, `segment.h`, `xattr.h`, `acl.h`, `gc.h`, and `iostat.h`.
- Kernel subsystems: VFS file/inode operations, folios and page cache, iomap direct I/O, writeback, block devices, fallocate, file locks, compat ioctl, uaccess, mount write accounting, UUID/NLS, file attributes, fadvise, fscrypt, fsverity, quotas, and tracepoints.
- Other F2FS modules provide block mapping, node traversal, segment allocation, checkpointing, GC, extent cache, compression, xattr/ACL, orphan/inode tracking, and quota/project support.

## Integration Points

- VFS enters this file through `f2fs_file_operations`, `f2fs_file_inode_operations`, and `f2fs_file_vm_ops`.
- GC integration is exposed to userspace through `F2FS_IOC_GARBAGE_COLLECT`, `F2FS_IOC_GARBAGE_COLLECT_RANGE`, `F2FS_IOC_FLUSH_DEVICE`, and defragmentation, all building `f2fs_gc_control` and calling `f2fs_gc`.
- Inline-data integration is frequent: write faults, truncation, preallocation, setattr, direct I/O selection, and fallocate must convert or preserve inline state consistently.
- Compression integration affects seek, truncate alignment, DIO eligibility, compression block release/reserve, full-file compress/decompress ioctls, stat attributes, and backend availability.
- Encryption and verity are surfaced through open, ioctl, DIO eligibility, stat attributes, and policy/key wrappers.
- Segment and block allocation paths interact with `f2fs_balance_fs`, `f2fs_map_blocks`, `f2fs_get_block_locked`, `f2fs_allocate_pinning_section`, extent caches, and valid block accounting.

## Risks

- Lock ordering is delicate across inode locks, `i_gc_rwsem`, operation locks, invalidate locks, page locks, DIO waits, and GC locks; mistakes can deadlock with checkpoint, GC, or writeback.
- Inline-to-block conversion must be atomic enough to avoid data loss or stale inline flags when writes, truncation, recovery, or fsync race.
- Direct-I/O fallback rules preserve older F2FS behavior; changing alignment or fallback conditions can break user-visible O_DIRECT semantics.
- Compression clusters impose alignment and accounting rules that truncation, seek, fallocate, and ioctl paths must respect.
- Pinned files and device-alias files intentionally reject operations that would create scattered blocks or inconsistent aliases.
- ioctl paths copy user data and mutate global filesystem state; permission, readonly, checkpoint, mount-write, and range validation failures must stay strict.
- Error paths often mark `SBI_NEED_FSCK`, stop checkpoints, or repair quota flags; suppressing these signals can hide persistent corruption.

## Test and Build Signals

- Build coverage needs `CONFIG_F2FS_FS`, plus matrix coverage for `CONFIG_COMPAT`, `CONFIG_F2FS_FS_COMPRESSION`, fscrypt, fsverity, POSIX ACL, quota, zoned block devices, and multi-device support.
- Runtime tests should cover mmap writes, fsync after rename/hardlink/compression, `SEEK_DATA`/`SEEK_HOLE`, inline data growth/shrink, fallocate/punch/collapse/insert paths, DIO alignment fallback, O_DIRECT partial fallback, pinned-file writes, and setattr truncation.
- ioctl tests should exercise atomic write commit/abort, GC/range GC, checkpoint, defrag, move range, flush device, resize, fslabel, pin file, compression block reserve/release, full-file compression/decompression, encryption/verity wrappers, and compat translations.
- Tracepoints and iostat counters provide behavioral signals for mapped I/O, direct I/O, buffered I/O, write paths, fiemap, fadvise, truncation, and GC-triggering ioctls.
