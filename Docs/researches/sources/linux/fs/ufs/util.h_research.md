# Research: sources/linux/fs/ufs/util.h

## Purpose
This header provides inline UFS utility logic for accessing split superblock buffers, decoding flavor-specific fields, directory entry metadata, inode ownership, block pointers, bitmap operations, free-fragment accounting, and UFS timestamp updates.

## Important APIs/Data Structures
`UCPI_UBH()` and `USPI_UBH()` return embedded grouped-buffer heads. `ufs_get_fs_state()`, `ufs_set_fs_state()`, `ufs_get_fs_npsect()`, `ufs_get_fs_qbmask()`, and `ufs_get_fs_qfmask()` decode superblock fields whose locations vary by flavor. Directory helpers include `ufs_get_de_namlen()`, `ufs_set_de_namlen()`, and `ufs_set_de_type()`. UID/GID helpers support old, 44BSD, and EFT encodings.

The header declares buffer helper functions from `util.c`, defines split-superblock accessors (`ubh_get_usb_first()` and related), bitmap helpers over `struct ufs_buffer_head`, block-fragment helpers (`ubh_isblockset()`, `ubh_clrblock()`, `ubh_setblock()`), direct block-pointer helpers for UFS1/UFS2, and `ufs_get_seconds()`.

## Control Flow
Most functions switch on encoding bits in `UFS_SB(sb)->s_flags`. Bitmap searches walk across non-contiguous buffer-head fragments using `s_bpfshift` and `s_bpfmask`. Fragment accounting scans a blockmap and increments/decrements fragment-length counters. Block-pointer helpers switch between 32-bit UFS1 and 64-bit UFS2 pointers. `ufs_get_seconds()` returns a wrapped lower 32-bit real-time value for superblock/cylinder timestamps.

## Dependencies
The header depends on Linux buffer-head and fs APIs, plus `swab.h` conversions and structures from `ufs_fs.h`/`ufs.h`. Many macros rely on local `uspi` or `sb` variables being in scope, matching the style of surrounding UFS code.

## Integration Points
Mount parsing, sync, inode read/write, directory manipulation, cylinder group allocation, and bitmap accounting all use these helpers. `util.c` provides non-inline buffer and folio functions declared here, while `super.c` and allocation files rely on the split-superblock and free-space helpers.

## Risks
The macros expose a high-risk interface because several depend on implicit variable names and raw pointer arithmetic into buffer heads. The comments flag potential concern around 44BSD directory name length handling. Bitmap helpers must respect `s_fpb` values of 1, 2, 4, or 8; unexpected geometry returns no action. Timestamp wrapping is intentional for UFS1-style fields but can surprise code expecting clamping.

## Test/Build Signals
Build signals include all UFS code compiling with macro call-site assumptions satisfied. Runtime signals include directory entry name/type handling across old and 44BSD formats, UID/GID round trips for old/44BSD/EFT encodings, bitmap allocation/free accounting, UFS1 and UFS2 block-pointer reads/writes, and superblock state updates around sync/remount.
