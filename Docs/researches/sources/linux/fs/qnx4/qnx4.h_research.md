# Research: sources/linux/fs/qnx4/qnx4.h

## Purpose
`qnx4.h` is the private header for the QNX4 filesystem implementation. It defines private superblock/inode state, shared helper declarations, debug macros, and safe directory-entry name handling.

## Important APIs/Data Structures
Key structures are `struct qnx4_sb_info`, `struct qnx4_inode_info`, and `union qnx4_directory_entry`. Inline helpers include `qnx4_sb()`, `qnx4_i()`, `qnx4_raw_inode()`, and `get_entry_fname()`. It declares `qnx4_iget()`, `qnx4_lookup()`, `qnx4_count_free_blocks()`, `qnx4_block_map()`, and directory operation tables.

## Control Flow
The header itself only supplies inline helper flow. `get_entry_fname()` validates matching status-byte offsets across inode/link/union forms, rejects empty or unused entries, chooses the correct filename field size based on link status, computes a bounded string length, and returns the common name pointer.

## Dependencies
It includes VFS definitions and QNX4 on-disk format definitions. Its debug macro maps to `printk` only when `QNX4_DEBUG` is enabled.

## Integration Points
All QNX4 implementation files include this header to share private inode access and directory-entry interpretation. The union workaround ensures both `dir.c` and `namei.c` use consistent name bounds for normal and link entries.

## Risks
The header encodes assumptions about on-disk layout offsets. If QNX4 format definitions change, the `BUILD_BUG_ON()` checks in `get_entry_fname()` are the guardrail. The declaration `qnx4_is_free()` is present even though this listed file set does not define it.

## Test/Build Signals
Build signals include successful compile-time offset checks and no string-overread warnings in directory handling. Runtime signals include consistent name emission and lookup for normal and link directory entries.
