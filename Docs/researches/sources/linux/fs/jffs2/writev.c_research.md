# Research: sources/linux/fs/jffs2/writev.c

## Purpose
`writev.c` provides direct MTD write wrappers for non-write-buffered JFFS2 paths and a single-buffer direct write helper. It also feeds summary collection when summary support is active.

## Important APIs And Data Structures
- `jffs2_flash_direct_writev()` calls `mtd_writev()` for vector writes.
- `jffs2_flash_direct_write()` calls `mtd_write()` for single-buffer writes.
- Both APIs use `struct jffs2_sb_info`, `struct kvec`, MTD offsets, and returned write lengths.

## Control Flow
`jffs2_flash_direct_writev()` first checks whether write buffering is disabled. In that case, if summary support is active, it calls `jffs2_sum_add_kvec()` to record the outgoing node. It then performs the actual vector write with `mtd_writev()`.

`jffs2_flash_direct_write()` writes a single buffer with `mtd_write()`. After the write call, it wraps the buffer in a one-element `kvec` and records it in the summary collector if summary support is active.

## Dependencies
- Includes Linux MTD APIs and `nodelist.h`.
- Depends on summary helpers declared by `summary.h` through the JFFS2 include chain.
- Direct wrappers are selected by `os-linux.h` macros when write buffering is disabled; write-buffered code in `wbuf.c` may still call direct lower-level MTD APIs separately.

## Integration Points
- Used by `os-linux.h` as `jffs2_flash_write()` and `jffs2_flash_writev()` in non-write-buffered builds.
- Used indirectly by `write.c`, `summary.c`, and `nodemgmt.c` when they perform flash writes on direct-write media.
- Summary entries produced here are later written by `summary.c` when the eraseblock closes.

## Risks
- In `jffs2_flash_direct_write()`, summary collection happens after `mtd_write()` regardless of the direct write return value; callers must handle failed writes and any summary side effects carefully.
- `jffs2_flash_direct_writev()` records summary before the MTD write, so a later write failure can leave collected summary state until higher-level failure handling disables or supersedes it.
- These wrappers do not enforce contiguity or padding; callers and reservation logic must guarantee valid flash offsets.

## Test And Build Signals
- Build both direct-write and write-buffer configurations to ensure macro selection and declarations remain consistent.
- Tests should cover summary-enabled direct writes, failed `mtd_write()` / `mtd_writev()` returns, and correct propagation of `retlen`.
- Runtime behavior is mostly visible through higher-level write failure warnings in `write.c` and summary warnings in `summary.c`.
