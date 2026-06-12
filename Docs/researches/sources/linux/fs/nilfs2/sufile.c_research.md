# Research: sources/linux/fs/nilfs2/sufile.c

## Purpose

`sufile.c` implements the NILFS segment usage metadata file. It tracks whether each segment is clean, dirty, active, or erroneous; allocates clean segments; frees or scraps segments; reports segment usage; resizes the segment array; handles fstrim discard ranges; and loads the sufile metadata inode.

This file is the persistent allocator and segment-state authority used by segment construction, recovery, resize, GC, and user-facing segment-usage operations.

## Important APIs/Data Structures

- `struct nilfs_sufile_info` embeds `struct nilfs_mdt_info` and adds in-memory clean segment count plus allocation range limits.
- `NILFS_SUI()` casts metadata private state to sufile private state.
- Block/offset helpers map a segment number to metadata block, entry index, entries per block, entries in range, and byte offset in a folio.
- Header helper `nilfs_sufile_get_header_block()` reads block 0 and converts a missing header into `-EIO`.
- Update APIs:
  - `nilfs_sufile_updatev()`
  - `nilfs_sufile_update()`
  - primitive callbacks for scrap, free, cancel-free, and set-error
- Allocation/control APIs:
  - `nilfs_sufile_set_alloc_range()`
  - `nilfs_sufile_alloc()`
  - `nilfs_sufile_mark_dirty()`
  - `nilfs_sufile_set_segment_usage()`
  - `nilfs_sufile_resize()`
- Query/update APIs:
  - `nilfs_sufile_get_ncleansegs()`
  - `nilfs_sufile_get_stat()`
  - `nilfs_sufile_get_suinfo()`
  - `nilfs_sufile_set_suinfo()`
- Maintenance APIs:
  - `nilfs_sufile_trim_fs()`
  - `nilfs_sufile_read()`

## Control Flow

Allocation locks the metadata semaphore, reads the sufile header, starts searching after `sh_last_alloc` within `allocmin..allocmax`, wraps through permitted ranges, reads segment-usage blocks, scans for a clean entry, marks it dirty, updates clean/dirty counters and `sh_last_alloc`, marks buffers dirty, and returns the segment number.

Free/scrap/cancel/error operations use the common update wrappers. They validate segment numbers, lock `mi_sem`, read the header and target usage block, invoke a primitive callback that changes entry flags and counters, marks buffers dirty, and marks the metadata inode dirty.

Resize locks the sufile, checks reserved-space constraints, truncates or expands segment entries, updates in-memory and on-disk clean counts, updates global segment count, and adjusts allocation range when shrinking.

`get_suinfo()` and `set_suinfo()` translate between on-disk `nilfs_segment_usage` entries and exported `nilfs_suinfo` records, adding/removing the virtual active flag as needed. `trim_fs()` scans clean segments in a byte range, coalesces contiguous clean segment extents, and issues discard requests.

`nilfs_sufile_read()` loads the sufile inode, initializes metadata private state, validates entry size, reads the on-disk inode, loads the header clean count, and initializes allocation bounds.

## Dependencies

This file includes the listed `mdt.h` and `sufile.h`, plus Linux filesystem, string, buffer-head, errno, and NILFS trace events. It depends on metadata block access and dirty marking from `mdt.h`, declarations and inline wrappers from `sufile.h`, superblock state through `the_nilfs`, and logging helpers from `nilfs.h`.

## Integration Points

- `segment.c` allocates next segments, marks active/current segments dirty, updates live block counts, frees GC segments provisionally, and cancels frees on failure.
- `recovery.c` frees, scraps, and allocates segments to repair state after roll-forward.
- `super.c` resizes the sufile during filesystem resize and sets allocation range after secondary superblock movement.
- `sufile.h` exposes wrappers such as `nilfs_sufile_freev()` and `nilfs_sufile_set_error()`.
- `mdt.h` provides the metadata inode state and block access used for all sufile I/O.

## Risks

- Header counters and `NILFS_SUI(sufile)->ncleansegs` must stay synchronized. Many paths update both on-disk and in-memory counts.
- Some update callbacks warn and return without failing when state is unexpected, so callers may continue after detecting an already-clean or unallocated segment.
- Allocation range handling is subtle during resize: expansion protects the future secondary superblock until migration completes, and shrinking must prevent allocation beyond `newnsegs`.
- `nilfs_sufile_set_suinfo()` accepts caller-provided updates and adjusts counters based on flag transitions. Validation must reject out-of-range segment numbers, invalid update flags, and impossible block counts.
- `trim_fs()` performs discards while holding a read lock on `mi_sem`; discard latency can extend metadata lock hold time.
- Segment usage hole blocks are treated differently by callers: sometimes holes are skipped, sometimes converted to `-EIO` or `-EINVAL`.

## Test/Build Signals

- Build success validates on-disk sufile entry/header field access and metadata helper contracts.
- Runtime signals include accurate clean/dirty segment counts, allocation never returning active/error/dirty segments, and sufile dirty metadata being included in checkpoint segments.
- Resize tests should cover expansion, shrinking with dirty/active segments, allocation-range reset, and secondary-superblock protection.
- GC/recovery tests should cover free/cancel-free/scrap paths and error marking after failed log writes.
- Trim tests should verify `range->len` reports discarded bytes and only clean segment ranges are discarded.
