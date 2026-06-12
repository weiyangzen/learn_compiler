# Research: sources/linux/fs/qnx4/namei.c

## Purpose
`namei.c` implements name lookup in QNX4 directories.

## Important APIs/Data Structures
The exported VFS lookup function is `qnx4_lookup()`. Internal helpers are `qnx4_match()` and `qnx4_find_entry()`. The code uses `union qnx4_directory_entry`, raw inode entries, link info entries, and buffer heads.

## Control Flow
`qnx4_lookup()` extracts the dentry name and length, calls `qnx4_find_entry()`, follows QNX4 link entries if the found entry has `QNX4_FILE_LINK`, and loads the target inode with `qnx4_iget()`. `qnx4_find_entry()` scans directory blocks by mapping logical block numbers through `qnx4_block_map()`, reads blocks, and advances fixed-size directory-entry offsets. `qnx4_match()` filters invalid entries through `get_entry_fname()` and compares exact lengths and bytes.

## Dependencies
It depends on buffer-head reads, `qnx4_block_map()`, `qnx4_iget()`, and shared directory-entry helpers from `qnx4.h`.

## Integration Points
`dir.c` installs `qnx4_lookup()` in `qnx4_dir_inode_operations`. Lookup must agree with readdir on linked-entry inode-number calculation so dentries point to the same files that directory listing reports.

## Risks
Lookup silently skips unreadable blocks and returns a negative dentry when not found. If linked-entry metadata is corrupt, lookup can compute an invalid inode number and rely on `qnx4_iget()` to reject it. The code has no filename length check beyond matching against on-disk entry lengths.

## Test/Build Signals
Runtime signals include successful lookup of normal and linked QNX4 directory entries, negative dentry creation for missing names, and debug output only when `QNX4_DEBUG` is enabled.
