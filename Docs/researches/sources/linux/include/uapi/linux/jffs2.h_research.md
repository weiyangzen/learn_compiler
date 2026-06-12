# Research: sources/linux/include/uapi/linux/jffs2.h

## Purpose
`jffs2.h` defines the on-flash node format for JFFS2, including magic values, compression identifiers, compatibility flags, node types, xattr prefixes, and raw node structures.

## Important APIs/Data Structures
Important declarations include packed integer wrappers `jint16_t`, `jint32_t`, and `jmode_t`; raw node structures `jffs2_unknown_node`, `jffs2_raw_dirent`, `jffs2_raw_inode`, `jffs2_raw_xattr`, `jffs2_raw_xref`, and `jffs2_raw_summary`; and unions `jffs2_node_union` and `jffs2_device_node`. Constants cover magic bitmasks, summary magic, maximum name length, minimum data length, compression types, compatibility behavior, node types, xattr namespaces, ACL version, and inode flags.

## Control Flow
JFFS2 scanning reads the common node header, checks magic/nodetype/totlen/header CRC, dispatches by node type, and then validates node-specific CRCs and payload lengths. Unknown node compatibility flags determine whether mount must fail, mount read-only, copy on garbage collection, or delete on garbage collection.

## Dependencies
The header includes `<linux/types.h>` and `<linux/magic.h>`. Comments note that some external environments must provide C99 integer types separately.

## Integration Points
It integrates with the JFFS2 filesystem driver, flash image builders, filesystem checkers, bootloader tooling, and xattr/ACL support for JFFS2 images.

## Risks
This is an on-media ABI: structure packing, endian wrappers, CRC coverage, and flexible payload lengths must be preserved exactly. Wrong-endian magic detection exists, but consumers still need explicit byteswap handling. Name length is capped at 254 because erased flash is `0xff`.

## Test/Build Signals
Build tests should verify packed structure sizes and field offsets. Runtime/image tests should parse known-good images, reject bad CRCs, detect wrong-endian magic, handle unknown compatibility flags, and round-trip dirent/inode/xattr nodes.
