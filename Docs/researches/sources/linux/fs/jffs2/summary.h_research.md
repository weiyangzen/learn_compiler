# Research: sources/linux/fs/jffs2/summary.h

## Purpose
`summary.h` declares the on-flash and in-memory data contracts for JFFS2 summaries, block state constants used by scanning, and the compile-time API surface for summary-enabled versus summary-disabled builds.

## Important APIs And Data Structures
- Block states: `BLK_STATE_ALLFF`, `BLK_STATE_CLEAN`, `BLK_STATE_PARTDIRTY`, `BLK_STATE_CLEANMARKER`, `BLK_STATE_ALLDIRTY`, and `BLK_STATE_BADBLOCK`.
- Size constants: `MAX_SUMMARY_SIZE`, `JFFS2_SUMMARY_NOSUM_SIZE`, per-entry size macros, and `JFFS2_SUMMARY_FRAME_SIZE`.
- Flash structures: `jffs2_sum_inode_flash`, `jffs2_sum_dirent_flash`, optional xattr/xref flash entries, and `jffs2_sum_marker`.
- Memory structures mirror flash entries but add linked-list `next` pointers.
- `struct jffs2_summary` tracks the collected list, byte count, entry count, padded bytes, and write buffer.

## Control Flow
With `CONFIG_JFFS2_SUMMARY`, the header exposes real functions implemented in `summary.c`, and `jffs2_sum_active()` returns true. Without it, the same API names compile to no-op or zero-return macros, and `jffs2_sum_active()` returns false.

The memory entries are collected while scanning or writing a block. Later they are serialized into the flash structures and terminated by a marker at the eraseblock end. During mount, the scanner reads the marker and summary node to reconstruct raw refs.

## Dependencies
- Includes `<linux/uio.h>` for `struct kvec` and `<linux/jffs2.h>` for raw JFFS2 node definitions and endian integer types.
- Relies on `struct jffs2_sb_info`, `struct jffs2_eraseblock`, and raw node structures from the broader JFFS2 headers included by implementation files.

## Integration Points
- `scan.c` uses block state constants and summary scan/add hooks.
- `summary.c` implements the enabled API.
- `nodemgmt.c` uses `JFFS2_SUMMARY_NOSUM_SIZE` and `JFFS2_SUMMARY_FRAME_SIZE` to reserve room and decide when to write summaries.
- `writev.c` and `wbuf.c` call `jffs2_sum_add_kvec()` through this API.

## Risks
- Packed variable-length structures must match the on-flash ABI exactly; size or field-order changes would break existing media.
- The disabled-build macros return success for most operations, so callers must not depend on side effects unless `jffs2_sum_active()` is true.
- `MAX_SUMMARY_SIZE` constrains allocation; larger summaries are intentionally unsupported.

## Test And Build Signals
- Compile with `CONFIG_JFFS2_SUMMARY=y` and unset to verify both real-function and macro paths.
- ABI-sensitive tests should assert expected structure sizes and summary marker placement.
- Images with dirents of varying name sizes and optional xattr entries exercise the variable-length entry macros.
