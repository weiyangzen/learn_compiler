# Research: sources/linux/fs/fs_dirent.c

## Purpose
This file provides generic conversion helpers between filesystem on-disk file type values, Linux directory-entry `DT_*` values, and inode mode bits.

## Important APIs/Data Structures
The exported APIs are `fs_ftype_to_dtype()`, `fs_umode_to_ftype()`, and `fs_umode_to_dtype()`. Static lookup tables map `FT_*` to `DT_*` and `DT_*` to `FT_*`.

## Control Flow
`fs_ftype_to_dtype()` bounds-checks an on-disk `FT_*` value and returns `DT_UNKNOWN` for out-of-range input. `fs_umode_to_ftype()` derives a `DT_*` index with `S_DT(mode)` and maps it to an `FT_*` value. `fs_umode_to_dtype()` composes both helpers to convert mode bits directly to a `DT_*` value.

## Dependencies
The file depends on `linux/fs_dirent.h` for `FT_*` and directory type definitions, `linux/export.h` for symbol exports, and standard mode-to-dirent macros.

## Integration Points
Filesystems can use these helpers when filling directory entries or translating between on-disk type encodings and VFS-visible types. The exports are GPL-only.

## Risks
The main risk is table mismatch with shared enum definitions. The code reduces risk by using designated initializers and returning unknown for invalid on-disk file types. It does not validate `S_DT(mode)` separately because it is expected to produce a valid `DT_*` index.

## Test/Build Signals
Build signals include GPL symbol exports. Runtime signals are straightforward: unknown or unsupported values map to `DT_UNKNOWN` or `FT_UNKNOWN`, while regular file, directory, symlink, character device, block device, FIFO, and socket types round-trip through the tables.
