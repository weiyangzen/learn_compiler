# Research: sources/linux/fs/isofs/rock.c

## Purpose
This file parses Rock Ridge and SUSP system-use fields embedded in ISO9660 directory records. It extracts long names, POSIX metadata, relocated directories, symlinks, timestamps, device numbers, and zisofs compression metadata.

## Important APIs and Data Structures
Public APIs are `get_rock_ridge_filename`, `parse_rock_ridge_inode`, and `isofs_symlink_aops`. `struct rock_state` tracks the current system-use buffer, continuation extent/offset/size, loop count, and inode. `rock_continue` follows `CE` continuation records with a `RR_MAX_CE_ENTRIES` limit. `rock_check_overflow` validates record-specific minimum sizes. `parse_rock_ridge_inode_internal` handles signatures such as `SP`, `CE`, `ER`, `PX`, `PN`, `TF`, `SL`, `RE`, `CL`, and `ZF`.

## Control Flow
Name parsing scans records after the ISO name field, honors `SP` skip offsets, follows continuations, concatenates `NM` components, truncates at `NAME_MAX`, and ignores relocated `RE` entries. Inode parsing similarly scans records, applying POSIX mode/link/uid/gid, device numbers, timestamps, symlink length accounting, directory relocation through `CL`, and zisofs `ZF` format parameters. Symlink read_folio rereads the original directory record, parses `SL` chunks, constructs the target path into the folio, and marks the folio uptodate.

## Dependencies
The file depends on `isofs.h`, `rock.h`, `iso_date` from `util.c`, inode lookup through `isofs_iget_reloc`, buffer-head reads, page-cache symlink operations, and optional `CONFIG_ZISOFS`.

## Integration Points
`inode.c` calls `parse_rock_ridge_inode` while building inodes and assigns `isofs_symlink_aops` for symlink inodes. `dir.c` and `namei.c` call `get_rock_ridge_filename` before falling back to Joliet or ISO names. `compress.c` consumes `ZF` metadata parsed here.

## Risks
All inputs are on-disk variable-length records, so overflow checks, continuation bounds, and loop limits are critical. Relocated directory recursion and self-references are explicitly rejected. Symlink construction must fit in a page and preserve separators across continued `SL` records.

## Test and Build Signals
Tests should mount Rock Ridge images with long names, symlinks, POSIX permissions/owners, device nodes, relocated directories, continuation records, malformed record lengths, and zisofs `ZF` entries.
