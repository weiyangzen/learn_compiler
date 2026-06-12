# Research: sources/linux/fs/qnx6/dir.c

## Purpose
`dir.c` implements QNX6 directory iteration and directory name search, including support for long filenames stored in the filesystem's longfile area.

## Important APIs/Data Structures
The public APIs are `qnx6_find_ino()`, `qnx6_dir_operations`, and `qnx6_dir_inode_operations`. Internal helpers include `qnx6_lfile_checksum()`, `qnx6_get_folio()`, `last_entry()`, `qnx6_longname()`, `qnx6_dir_longfilename()`, `qnx6_long_match()`, and `qnx6_match()`.

## Control Flow
Directory iteration aligns `ctx->pos` to entry boundaries, walks directory folios, and emits short names directly. Entries with size greater than `QNX6_SHORT_NAME_MAX` are treated as long-name entries; the code reads the long filename from `sbi->longfile`, validates size, optionally checks the custom checksum, and emits that name. Lookup uses `qnx6_find_ino()`, starting from a cached page index in the directory inode, scanning pages circularly, matching short entries by size/name, and matching long entries via the longfile area.

## Dependencies
The file depends on folio-based pagecache reads, QNX6 endian helpers, directory format definitions, `sbi->longfile`, VFS directory helpers, and the `mmi_fs` mount option for checksum behavior.

## Integration Points
`qnx6_iget()` installs these operations on directory inodes. `namei.c` calls `qnx6_find_ino()` for VFS lookup. The longfile private inode is created in `inode.c` from the active superblock root node.

## Risks
Long filename handling trusts several on-disk offsets after size checks. The checksum mismatch is informational rather than fatal except for MMI filesystems where it is skipped. Error handling during iteration can stop emission without surfacing every corruption as a hard error.

## Test/Build Signals
Runtime signals include correct listing and lookup of short and long names, correct wraparound lookup caching through `i_dir_start_lookup`, and root directory validation seeing `.` and `..`.
