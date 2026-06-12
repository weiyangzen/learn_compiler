# Research: sources/linux/include/linux/fs/super.h

## Purpose
`super.h` provides inline VFS helpers for superblock write-freeze exclusion, read-only checks, block-device superblock identity, encoding access, and superblock block-size/freeze entry points.

## Important APIs/Data Structures
The key APIs are `sb_start_write()`, `sb_end_write()`, `sb_start_pagefault()`, `sb_end_pagefault()`, `sb_start_intwrite()`, and trylock variants, all backed by `struct super_block.s_writers`. `sb_rdonly()`, `sb_is_blkdev_sb()`, `sb_encoding()`, `sb_same_encoding()`, `sb_has_encoding()`, `sb_set_blocksize()`, `sb_min_blocksize()`, `freeze_super()`, and `thaw_super()` expose common superblock operations.

## Control Flow
Callers enter a freeze-protected region with a start helper, perform the write/page-fault/internal operation, then call the matching end helper. The helpers map public operations to `SB_FREEZE_WRITE`, `SB_FREEZE_PAGEFAULT`, or `SB_FREEZE_FS` levels and use per-cpu rwsems.

## Dependencies
It includes `linux/fs/super_types.h` and `linux/unicode.h`, and depends on lockdep/percpu rwsem primitives and `CONFIG_UNICODE` conditionals.

## Integration Points
This header is used by write paths, page-fault handlers, filesystems, and mount/freeze code that coordinate against `freeze_super()` and `thaw_super()`.

## Risks
Incorrect start/end pairing can leak freeze protection or permit writes during freezing. Lock ordering is significant: write freeze protection is expected outside inode locks, while pagefault protection is near `mmap_lock`.

## Test/Build Signals
Build coverage should include VFS and filesystem write paths. Runtime signals include lockdep warnings, freeze/thaw hangs, and Unicode casefold behavior when `CONFIG_UNICODE` is enabled.
