# Research: sources/linux/fs/affs/amigaffs.h

## Purpose
Defines AFFS on-disk magic numbers, block types, subtype constants, date formats, root/header/tail/data block layouts, symlink layout, and protection bit masks.

## Important APIs/data structures
- Filesystem signatures include `FS_OFS`, `FS_FFS`, international and dircache variants, plus MUFS variants.
- Block primary/secondary type constants include `T_SHORT`, `T_LIST`, `T_DATA`, `ST_ROOT`, `ST_USERDIR`, `ST_FILE`, `ST_SOFTLINK`, `ST_LINKFILE`, and `ST_LINKDIR`.
- `struct affs_root_head`, `affs_root_tail`, `affs_head`, `affs_tail`, and `affs_data_head` describe disk blocks.
- `struct slink_front` describes stored symlink text.
- `FIBF_*` constants encode Amiga protection bits and the Linux-modified mask.

## Control flow
No executable flow; all users interpret raw buffer-head data through these layout definitions and constants.

## Dependencies
Requires Linux integer/endian types through includers. Layouts assume big-endian on-disk fields and block-tail placement computed by `affs.h` macros.

## Integration points
`super.c` detects filesystem variants using signatures. `inode.c`, `file.c`, `dir.c`, `namei.c`, `bitmap.c`, `symlink.c`, and `amigaffs.c` all use these structures to read/write on-disk metadata.

## Risks
The structures model legacy disk formats; padding or endian mistakes would break compatibility. OFS and FFS share many structures but differ in data-block payload handling. Protection bits invert some Linux permission meanings, so translation must remain centralized.

## Test/build signals
Compile with `CONFIG_AFFS_FS`. Runtime signals include successful mount detection for each signature family and correct parsing of root, file header, data, and symlink blocks.
