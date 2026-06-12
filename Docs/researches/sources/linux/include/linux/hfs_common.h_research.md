# Research: sources/linux/include/linux/hfs_common.h

## Purpose
This header centralizes shared HFS and HFS+ filesystem constants, disk-format structures, and B-tree/catalog record layouts. It is a contract header for code that parses or emits classic Apple volume metadata.

## Important APIs/Data Structures
It defines magic values, fixed block sizes, CNIDs, fork identifiers, file/folder flags, and packed on-disk structures such as `hfs_mdb`, `hfsplus_vh`, catalog keys/records, extent records, permissions, B-tree node descriptors, and attribute-tree records.

## Control Flow
There is no executable control flow beyond debug macro expansion. Runtime behavior comes from users interpreting packed big-endian fields, selecting catalog/extent/attribute union members by record type, and using constants to validate volume headers and node kinds.

## Dependencies
The header depends on Linux integer and endian types made available by includers, packed structure attributes, `current`/`pr_debug` for `hfs_dbg`, and `KBUILD_MODNAME` for logging prefixing.

## Integration Points
HFS and HFS+ superblock, catalog, extent, attribute, and B-tree code include this file to share exact disk layout definitions. It also informs VFS metadata translation through permission, Finder info, symlink, hardlink, and xattr constants.

## Risks
Packed structures and big-endian fields must be handled with endian conversion and alignment care. Union member selection depends on trusted type fields; corrupt media can drive invalid lengths, CNIDs, extents, or B-tree node metadata.

## Test/Build Signals
Build coverage should include HFS/HFS+ filesystem objects. Useful tests mount valid and damaged HFS/HFS+ images, exercise catalog/extents/xattrs, and verify endian-correct parsing of volume headers and B-tree records.
