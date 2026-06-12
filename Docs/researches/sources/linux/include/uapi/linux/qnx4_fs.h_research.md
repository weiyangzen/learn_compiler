# Research: sources/linux/include/uapi/linux/qnx4_fs.h

## Purpose
Defines QNX4 filesystem on-disk structures and constants used by the Linux QNX4 filesystem implementation and userspace parsers.

## Important APIs/Data Structures
Important structures include inode entries, link info, extent blocks, superblock layout, and name/extent limits such as `QNX4_SHORT_NAME_MAX`, `QNX4_NAME_MAX`, and `QNX4_MAX_XTNTS_PER_XBLK`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `qnx4_inode_entry`, `qnx4_link_info`, `qnx4_xblk`, `qnx4_super_block`. Representative enums: none found in this header. Representative macros: `_LINUX_QNX4_FS_H`, `QNX4_ROOT_INO`, `QNX4_MAX_XTNTS_PER_XBLK`, `QNX4_FILE_USED`, `QNX4_FILE_MODIFIED`, `QNX4_FILE_BUSY`, `QNX4_FILE_LINK`, `QNX4_FILE_INODE`, `QNX4_FILE_FSYSCLEAN`, `QNX4_I_MAP_SLOTS`, `QNX4_Z_MAP_SLOTS`, `QNX4_VALID_FS`, `QNX4_ERROR_FS`, `QNX4_BLOCK_SIZE`, `QNX4_BLOCK_SIZE_BITS`, `QNX4_DIR_ENTRY_SIZE`.

## Control Flow
Filesystem code reads the QNX4 superblock, traverses inode and extent records, and interprets directory/link entries using these fixed on-disk layouts.

## Dependencies
Includes `linux/types.h` and `linux/qnxtypes.h` for QNX-specific scalar and extent types. Direct includes: `linux/types.h`, `linux/qnxtypes.h`, `linux/magic.h`. Include guard: `_LINUX_QNX4_FS_H`.

## Integration Points
Used by the QNX4 filesystem driver, fsck/debug tooling, and any reader that needs Linux-compatible QNX4 disk layout definitions.

## Risks
These structures describe persistent disk format. Packing, field widths, and name-size constants must not drift from existing QNX4 media.

## Test/Build Signals
Signals include QNX4 filesystem build coverage, mount/read tests against known images, endian/layout checks, and directory/extent traversal tests.
