# Research: sources/linux/fs/adfs/dir_fplus.c

## Purpose
Implements the ADFS F+ "big directory" operation table. It validates F+ directory headers and tails, reads directory buffers, iterates entries for VFS readdir, updates per-entry metadata, and recomputes the directory sequence/check byte before writeback.

## Important APIs/data structures
- `adfs_fplus_dir_ops` exports `.read`, `.iterate`, `.setpos`, `.getnext`, `.update`, and `.commit` for the generic ADFS directory layer.
- `struct adfs_bigdirheader`, `struct adfs_bigdirentry`, and `struct adfs_bigdirtail` from `dir_fplus.h` define the on-disk layout.
- `struct adfs_dir` carries buffer-head arrays plus `bighead`, `bigtail`, `pos`, and `parent_id` state.
- `struct object_info` is filled from directory entries and is later consumed by inode and directory update paths.

## Control flow
`adfs_fplus_read()` first reads one block, validates the header, optionally warns on size mismatch, reads the full directory, locates and validates the tail, checks the computed check byte, and records the parent object id. Iteration maps `ctx->pos - 2` to an F+ entry index, repeatedly calls `adfs_fplus_getnext()`, emits names with `dir_emit()`, and advances `ctx->pos`. Metadata updates linearly scan entries until the requested indirect address is found, rewrite load/exec/length/address/attribute fields, and `adfs_fplus_commit()` advances the sequence bytes and refreshes the check byte.

## Dependencies
Depends on `adfs_dir_read_buffers()`, `adfs_dir_copyfrom()`, `adfs_dir_copyto()`, `adfs_dir_relse()`, and `adfs_object_fixup()` from the surrounding ADFS directory code, plus endian helpers, `ALIGN()`, `ror32()`, and VFS `dir_context` helpers.

## Integration points
Selected by `adfs_fill_super()` for discs with `format_version != 0`. The operation table is used by higher-level ADFS directory helpers to look up children, update inode metadata in parent directories, and serve `iterate_shared` through the ADFS directory file operations.

## Risks
The code trusts validated size fields for later offset calculations; malformed image coverage should stress maximum directory size, aligned name table sizes, and entry counts. `adfs_fplus_update()` matches only by indirect address and returns `-ENOENT` if the parent directory no longer contains the object, which matters because ADFS stores parent id in the inode and cannot handle cross-directory rename robustly. Check byte and sequence handling must stay synchronized with any future mutating directory operations.

## Test/build signals
Build signal is `CONFIG_ADFS_FS` with F+ directory support compiled into `fs/adfs`. Runtime signals include mounting an F+ ADFS image, successful root directory enumeration, warning-free validation of header/tail/checkbyte, and metadata persistence after chmod/truncate/mtime changes that call `adfs_dir_update()`.
