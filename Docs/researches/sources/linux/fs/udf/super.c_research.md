# Research: sources/linux/fs/udf/super.c

## Purpose
`super.c` implements UDF filesystem registration, mount option parsing, superblock allocation and teardown, descriptor sequence scanning, partition/fileset loading, LVID open/close/update handling, and `statfs` free-space reporting.

## Important APIs/Data Structures
- `udf_fstype`, `udf_context_ops`, and `udf_sb_ops` register UDF with the VFS.
- `struct udf_options` stores parsed mount options before they are copied into `struct udf_sb_info`.
- `udf_fill_super()` is the main mount entry point.
- `udf_load_vrs()`, `udf_scan_anchors()`, `udf_load_sequence()`, and `udf_process_sequence()` find and load the prevailing volume descriptor sequence.
- `udf_load_logicalvol()`, `udf_load_partdesc()`, `udf_load_metadata_files()`, and `udf_load_vat()` build in-memory partition maps.
- `udf_open_lvid()`, `udf_close_lvid()`, `udf_sync_fs()`, and `lvid_get_unique_id()` manage logical volume integrity state.
- `udf_statfs()` and free-space helpers report block and pseudo-inode counts.

## Control Flow
Mount starts by allocating `udf_sb_info`, copying parsed options, choosing a session, setting superblock operations, then either using the requested block size or scanning logical block sizes up to 4096. `udf_load_vrs()` checks the VRS unless `novrs` is set, derives the last block, scans standard anchor locations, and loads the descriptor sequence referenced by the anchor.

Descriptor processing first records the highest sequence-number instances of primary, logical, implementation-use, unallocated-space, and partition descriptors. It then reloads important descriptors in dependency order: primary volume, logical volume, and partition descriptors. Logical volume parsing allocates partition maps, recognizes type-1, virtual, sparable, and metadata maps, loads LVID chains, and enforces write compatibility.

After descriptors load, `udf_fill_super()` validates UDF revision limits, write compatibility, selected partition access, fileset location, LVID state, and root inode loading. Writable mounts open the LVID and mark inconsistent media when appropriate. Unmount and remount close/open LVID state as needed.

## Dependencies
This file depends on the UDF descriptor layouts, partition translation, inode loading, filename/time conversion, NLS loading, block-device helpers, fs_context parsing, buffer-head I/O, and UDF allocation mutex/flags.

## Integration Points
All other UDF files depend on `s_fs_info` initialized here. `namei.c` updates LVID file/dir counters through `udf_sb_lvidiu()` and unique IDs through `lvid_get_unique_id()`. `partition.c` uses metadata inode discovery exported here. `unicode.c` uses `s_nls_map` set here. UDF inode allocation/writeback uses the superblock operations registered here.

## Risks
Mount behavior is highly sensitive to corrupted on-disk descriptors, block-size probing, anchor fallback ordering, and read-write compatibility decisions. Missing or damaged LVID forces read-only behavior or mount failure because unique IDs cannot be generated. Partition descriptor validation deliberately rejects unsupported free-space formats for writable mounts. LVID and sparing/bitmap state must be released on all error paths to avoid leaked buffer heads or inodes.

## Test/Build Signals
Build signals include module registration, fs_context parser, UDF inode cache, export operations, and buffer-head APIs. Runtime signals include notices for failed block-size scans, warnings for missing VRS/anchors/fileset, read/write revision errors, damaged LVID, metadata loading failures, and free-space counting errors. Useful tests mount UDF 1.50, 2.01, 2.50 metadata, VAT, sparable, read-only, and corrupted images, with remount read-only/read-write transitions and `statfs` validation.

