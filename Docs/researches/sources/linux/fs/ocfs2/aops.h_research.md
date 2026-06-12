# Research: sources/linux/fs/ocfs2/aops.h

## Purpose
This header exposes the OCFS2 address-space helper API used outside `aops.c`. It declares the shared write-begin/write-end machinery, block mapping helpers, inline-data helpers, buffer walking utility, folio cleanup helper, and the direct-I/O lock-state encoding stored in `kiocb->private`.

## Important APIs and Data Structures
`ocfs2_write_type_t` distinguishes buffered, direct, and mmap writes. `ocfs2_write_begin_nolock()` and `ocfs2_write_end_nolock()` let callers that already hold OCFS2 locks reuse the core write path. `ocfs2_get_block()` is the block-mapping callback for buffer-head and direct-I/O code. `ocfs2_map_folio_blocks()` maps already allocated clusters into folio buffers, and `walk_page_buffers()` applies a callback over buffer-head ranges.

The `ocfs2_iocb_*` macros use bits in `iocb->private` to tell direct-I/O completion whether an OCFS2 read/write lock is held and at what level. `enum ocfs2_iocb_lock_bits` names those bit positions.

## Control Flow
Callers initialize iocb lock state before direct I/O, set the lock bit and level after taking the cluster read/write lock, and completion clears the bit and unlocks according to the stored level. Write callers enter `ocfs2_write_begin_nolock()` with a dinode buffer and optional mmap folio, receive a target folio plus opaque `fsdata`, and later pass that `fsdata` to `ocfs2_write_end_nolock()`.

## Dependencies
The header depends on Linux `fs.h` types such as `struct address_space`, `struct folio`, `struct inode`, `struct kiocb`, `struct buffer_head`, and `handle_t`. Its declarations are implemented by `aops.c` and depend indirectly on OCFS2 locking, journaling, and extent allocation.

## Integration Points
This is the contract between OCFS2 file, mmap, direct-I/O, and address-space code. It lets code paths outside the normal VFS `write_begin`/`write_end` pair reuse the same allocation and journaling logic while controlling lock acquisition themselves.

## Risks
The `kiocb->private` bit encoding assumes that no other direct-I/O user stores unrelated pointers there while OCFS2 completion needs lock state. Callers must pair begin/end helpers exactly, preserve `fsdata`, and satisfy the "nolock" preconditions; otherwise folio locks, journal handles, inode locks, or direct-I/O cluster locks can leak.

## Test and Build Signals
Build signals are consumers compiling against these prototypes and the address-space operation table. Runtime signals include successful buffered writes, mmap writes, and direct-I/O completion with correct rw-lock release and no stale `iocb->private` lock bit.
