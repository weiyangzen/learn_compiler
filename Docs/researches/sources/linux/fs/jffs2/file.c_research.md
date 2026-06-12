# Research: sources/linux/fs/jffs2/file.c

## Purpose
Implements regular-file VFS operations, address-space operations, folio read/write handling, and fsync for JFFS2.

## Important APIs/data structures
- `jffs2_file_operations` exposes read/write, mmap preparation, splice, fsync, ioctl, and lease operations.
- `jffs2_file_inode_operations` exposes ACL, setattr, and xattr support for regular files.
- `jffs2_file_address_operations` provides `read_folio`, `write_begin`, and `write_end`.
- `jffs2_fsync()` flushes file data and triggers write-buffer GC flushing for the inode.

## Control flow
Reads lock the inode's JFFS2 semaphore and call `jffs2_read_inode_range()` into the mapped folio. `write_begin()` handles sparse extension by writing a `JFFS2_COMPR_ZERO` hole node when the write starts beyond EOF, then obtains and reads the target folio while holding `alloc_sem` to avoid GC read deadlocks. `write_end()` writes the changed page range, sometimes expanding to the start of the page for full-page-tail writes, through `jffs2_write_inode_range()`, updates i_size/i_blocks/timestamps, and clears folio uptodate if the medium write was short.

## Dependencies
- Uses Linux VFS, folio/pagecache, highmem mapping, file lock, CRC, and time APIs.
- Depends on nodelist/write/read helpers and JFFS2 inode/superblock accessors.
- Fsync integrates with write-buffer helpers through `jffs2_flush_wbuf_gc()`.

## Integration points
- `dir.c` and `fs.c` assign these operation tables to regular files and some special nodes.
- Lower write code handles compression, raw inode construction, reservations, and fragment insertion.
- GC calls `__jffs2_read_folio()` to read pages while rewriting live dnodes.

## Risks
- Lock ordering between folio locks, `f->sem`, and `c->alloc_sem` is delicate and documented by comments; violating it can deadlock with GC.
- `write_end()` writes full pages or aligned ranges even for short user writes, so partial write accounting must subtract padding correctly.
- Sparse extension writes a hole node before the actual write, creating additional failure modes under ENOSPC.
- Short medium writes leave cache state invalidated and must propagate errors through `mapping_set_error()`.

## Test/build signals
- Generic filesystem read/write, mmap-readonly, splice, fsync, sparse file, and ENOSPC tests exercise this file.
- Folio/pagecache API signature changes are build-time signals.
- Runtime warnings or BUGs around non-uptodate folios indicate pagecache/GC locking regressions.
