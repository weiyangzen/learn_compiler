# Research: sources/linux/fs/hpfs/hpfs.h

## Purpose
This header documents and defines HPFS on-disk structures, constants, magic numbers, and small layout helpers.

## Important APIs and Data Structures
It defines sector-number typedefs, boot block, super block, spare block, bad block and hotfix layout comments, code-page directory/data structures, dnodes, dirents, B+ tree leaf/internal nodes, B+ tree headers, fnodes, anodes, and extended attributes. Key magic constants include `BB_MAGIC`, `SB_MAGIC`, `SP_MAGIC`, `CP_DIR_MAGIC`, `CP_DATA_MAGIC`, `DNODE_MAGIC`, `FNODE_MAGIC`, and `ANODE_MAGIC`.

## Control Flow
There is no executable control flow except inline helpers such as `bp_internal()`, `bp_fnode_parent()`, `fnode_in_anode()`, `fnode_is_dir()`, `ea_indirect()`, and `ea_in_anode()`. Runtime code maps disk sectors into these structures and uses the flags/magic fields to decide how to traverse allocation, directory, and EA data.

## Dependencies
The header requires endianness definitions and Linux integer/endian types. Its layout is consumed by all HPFS implementation files in this directory.

## Integration Points
`map.c` validates magic numbers and layout fields. `anode.c` traverses B+ tree headers and nodes. `dnode.c` manipulates dnodes and dirents. `ea.c` interprets extended attributes. `inode.c` and `namei.c` fill fnodes and dirents during metadata updates.

## Risks
These structures must match the on-disk HPFS format exactly, including little-endian fields and bitfield ordering. The file comments note that some HPFS details are inferred, so unsupported HPFS386 structures can appear and must be handled conservatively.

## Test and Build Signals
Build signals are successful compilation on supported endian configurations. Runtime signals include correct magic validation, directory traversal, file extent lookup, EA parsing, and rejection of HPFS386 ACL/XPERM features not supported by the driver.
