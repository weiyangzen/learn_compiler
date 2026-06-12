# Research: sources/linux/fs/ntfs3/fsntfs.c

## Purpose
This file contains core NTFS3 filesystem helpers that are not tied to one VFS operation: NTFS record fixup handling, system file discovery, log replay support, cluster and MFT allocation, low-level run/block I/O, security descriptor storage, reparse/object-id index setup, deallocation, Windows name validation, and volume label updates. It is the shared service layer used by inode, attribute, index, mount, and metadata-management code.

## Important APIs and Data Structures
Important exported helpers include `ntfs_fix_pre_write()`, `ntfs_fix_post_read()`, `ntfs_extend_init()`, `ntfs_loadlog_and_replay()`, `ntfs_look_for_free_space()`, `ntfs_check_free_space()`, `ntfs_look_free_mft()`, `ntfs_mark_rec_free()`, `ntfs_clear_mft_tail()`, `ntfs_refresh_zone()`, `ntfs_update_mftmirr()`, `ntfs_set_state()`, `ntfs_sb_write_run()`, `ntfs_read_run_nb_ra()`, `ntfs_get_bh()`, `ntfs_write_bh()`, `ntfs_vbo_to_lbo()`, `ntfs_security_init()`, `ntfs_get_security_by_id()`, `ntfs_insert_security()`, `ntfs_reparse_init()`, `ntfs_objid_init()`, `ntfs_insert_reparse()`, `ntfs_remove_reparse()`, `mark_as_free_ex()`, `run_deallocate()`, `valid_windows_name()`, and `ntfs_set_label()`. The file also defines global NTFS system-name constants such as `NAME_MFT`, `I30_NAME`, `SII_NAME`, `SDH_NAME`, `SDS_NAME`, and `SR_NAME`, plus default security descriptor bytes in `s_default_security`.

## Control Flow
Record I/O flows through fixup insertion before write and fixup validation/removal after read. Mount-time metadata flow loads `$Extend`, optional `$ObjId`, `$Quota`, `$Reparse`, `$UsnJrnl`, `$Secure`, and index roots, while log replay temporarily installs `$MFT`, replays `$LogFile`, invalidates the block device cache, and optionally clears the log stream. Allocation flow locks the cluster or MFT bitmap, searches cached hints and reserved zones, extends `$MFT` when needed, formats new MFT tail records, and marks records or clusters used/free. Security insertion searches `$Secure::$SDH` for an existing descriptor by hash, writes the descriptor and its mirror into `$SDS`, then inserts `$SII` and `$SDH` index entries.

## Dependencies
The file depends on NTFS on-disk structures from `ntfs.h`, in-memory state from `ntfs_fs.h`, bitmap windows, runlist helpers, attribute resizing and run packing, index APIs, MFT inode helpers, buffer heads, block device/page-cache I/O, discard support, NLS conversion, and log replay helpers. It also depends on Linux superblock state, inode dirtying, rwsem/mutex locking, and block I/O primitives.

## Integration Points
Inode creation and deletion use MFT record allocation and cluster deallocation helpers. Index code uses the record and buffer-head I/O helpers. Mount and superblock setup use system-file initialization, `$Secure`, `$Reparse`, and `$ObjId` initialization. Attribute code uses free-space checks and run writes. Error paths call `ntfs_set_state()` or `ntfs_bad_inode()` to propagate corruption state to `$Volume`. Name creation paths call `valid_windows_name()` when Windows-compatible names are required.

## Risks
This file manipulates persistent metadata under multiple lock classes, so lock ordering and partial-failure cleanup are high risk. MFT growth is recursive by design and relies on reserving records to avoid allocation loops. Fixup mistakes corrupt multi-sector records. Security descriptor insertion writes multiple coupled structures and mirrored data, so failure after one write can leave recoverable but dirty metadata. Bitmap inconsistencies deliberately mark the volume dirty, but missed checks can allocate already-used clusters or free live ones.

## Test and Build Signals
Build coverage requires the NTFS3 module with buffer-head, block I/O, and optional discard support. Runtime signals include mounting dirty and clean NTFS volumes, replaying `$LogFile`, creating files until `$MFT` extends, allocating and freeing fragmented files, reading/writing index buffers with fixups, creating symlinks/reparse points, exercising security descriptor reuse, validating Windows-name rejection, setting labels, and checking that corruption paths mark the volume dirty rather than silently proceeding.
