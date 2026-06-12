# Research: sources/linux/fs/befs/befs.h

## Purpose
This header defines the in-memory BeFS superblock and inode state, shared error codes, debug API declarations, and address conversion helpers used by all BeFS implementation files.

## Important APIs/Data Structures
Key structures are `struct befs_mount_options`, `struct befs_sb_info`, and `struct befs_inode_info`. Important helpers are `BEFS_SB`, `BEFS_I`, `iaddr2blockno`, `blockno2iaddr`, and `befs_iaddrs_per_block`. The header also declares debug dump functions and `enum befs_err`.

## Control Flow
There is no standalone control flow. The inline helpers convert between BeFS allocation-group block runs and linear block numbers, and expose private VFS state from public `super_block` and `inode` objects.

## Dependencies
It includes `befs_fs_types.h` for disk layout types and `endian.h` for byte-order conversion helpers. It relies on Linux VFS structures and NLS table declarations through included kernel headers elsewhere.

## Integration Points
Every BeFS source file includes this header. `linuxvfs.c` stores mount options and inode data in these structures; `datastream.c` and `io.c` use block address helpers; `debug.c` and `super.c` use the shared declarations.

## Risks
Address conversion assumes `ag_shift` and allocation-group fields were validated by superblock loading. Misconfigured `byte_order` or block size corrupts all downstream inline calculations. The `i_data` union means symlink and datastream interpretations must match inode flags.

## Test/Build Signals
Build signals are type consistency across all BeFS objects. Runtime signals include correct block mapping for root directory lookup, correct uid/gid/debug/iocharset option storage, and no mismatch between disk and in-memory address conversions.
