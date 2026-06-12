# Research: sources/linux/fs/qnx6/super_mmi.c

## Purpose
`super_mmi.c` handles the QNX6 MMI filesystem superblock variant used when the `mmi_fs` mount option is set.

## Important APIs/Data Structures
The main API is `qnx6_mmi_fill_super()`. Helper `qnx6_mmi_copy_sb()` copies common fields from `struct qnx6_mmi_super_block` into a regular `struct qnx6_super_block` layout. It uses `struct qnx6_sb_info` to store the active superblock buffer and block offset.

## Control Flow
The function reads the first MMI superblock at block 0, verifies magic and checksum, computes the second superblock offset from block count and superblock area, changes the VFS block size to the filesystem block size, rereads the first block, reads and validates the second superblock, allocates a temporary regular superblock copy, selects the higher-serial superblock as active, copies it into the chosen buffer, stores `sbi->sb_buf` and `sbi->sb`, releases the inactive buffer, sets `s_blks_off`, and returns the active converted superblock.

## Dependencies
It depends on buffer-head I/O, CRC32, QNX6 endian conversion helpers, and the MMI and regular superblock format definitions.

## Integration Points
`qnx6_fill_super()` delegates to this file when `QNX6_MOUNT_MMI_FS` is set. The returned converted superblock is then used by the normal QNX6 mount path for inode tree setup and root validation.

## Risks
Changing block size invalidates earlier buffers, so rereading is required and failure paths must release whichever buffers remain. The second-superblock checksum error message names superblock #1 in one path, which could confuse diagnosis. Serial comparison uses `>` here while the normal path uses `>=`.

## Test/Build Signals
Runtime signals include successful `mmi_fs` mounts, checksum rejection for either superblock, active-superblock logs, and correct `s_blks_off` equal to the superblock area divided by block size.
