# Research: sources/linux/fs/nilfs2/sufile.h

## Purpose

`sufile.h` declares the NILFS segment usage file API. It exposes segment allocation, free/scrap/cancel/error operations, segment usage statistics, resizing, reading, and trimming helpers to segment construction, recovery, superblock management, and ioctl-style callers.

## Important APIs/Data Structures

- `nilfs_sufile_get_nsegments()` reads the current number of segments from `the_nilfs`.
- `nilfs_sufile_get_ncleansegs()` returns the in-memory clean segment count.
- Allocation and update declarations include `nilfs_sufile_set_alloc_range()`, `nilfs_sufile_alloc()`, `nilfs_sufile_mark_dirty()`, and `nilfs_sufile_set_segment_usage()`.
- Query and external update declarations include `nilfs_sufile_get_stat()`, `nilfs_sufile_get_suinfo()`, and `nilfs_sufile_set_suinfo()`.
- Generic update engines `nilfs_sufile_updatev()` and `nilfs_sufile_update()` accept primitive callbacks for single or vector segment updates.
- Primitive callbacks declared here implement scrap, free, cancel-free, and set-error state changes.
- Inline wrappers provide typed operations:
  - `nilfs_sufile_scrap()`
  - `nilfs_sufile_free()`
  - `nilfs_sufile_freev()`
  - `nilfs_sufile_cancel_freev()`
  - `nilfs_sufile_set_error()`
- Maintenance declarations include `nilfs_sufile_resize()`, `nilfs_sufile_read()`, and `nilfs_sufile_trim_fs()`.

## Control Flow

Callers use the inline wrappers for common segment state transitions. Each wrapper delegates to the common update engine in `sufile.c`, passing a callback that edits the target segment-usage entry and adjusts header counters. Vector wrappers additionally report how many entries were modified before an error.

Segment construction generally allocates or marks dirty through the direct APIs, frees groups through `freev()`, and cancels partial frees through `cancel_freev()` if log construction fails.

## Dependencies

This header includes Linux filesystem and buffer-head types plus the listed `mdt.h`. Through `mdt.h`, it depends on the metadata-file state and `nilfs.h` definitions.

## Integration Points

- `segment.c` uses nearly all wrappers during normal log construction, abort cleanup, and GC.
- `recovery.c` uses free, scrap, and allocation helpers to repair segment state after roll-forward.
- `super.c` uses resize and allocation-range APIs during filesystem resize.
- `sufile.c` implements the declared functions and callback primitives.

## Risks

- Inline wrappers hide whether the update creates missing metadata blocks. For example, scrap uses `create=1`, while free and cancel-free use `create=0`.
- Vector operations can partially complete and rely on `ndone` for rollback. Callers must use `ndone` correctly.
- `nilfs_sufile_set_error()` marks segments permanently unusable; callers should use it only after confirmed write failures.
- `nilfs_sufile_get_nsegments()` assumes `sufile->i_sb->s_fs_info` is a valid `the_nilfs`.

## Test/Build Signals

- Build success validates update callback signatures and wrapper compatibility with `sufile.c`.
- Runtime signals include successful segment allocation/free/cancel sequences, correct partial-update rollback during GC, and accurate stat/suinfo output.
- Resize and recovery paths are important integration tests because they use the higher-risk wrappers in unusual states.
