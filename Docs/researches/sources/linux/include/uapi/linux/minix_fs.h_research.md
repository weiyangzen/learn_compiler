# Research: sources/linux/include/uapi/linux/minix_fs.h

## Purpose
This header defines Minix filesystem on-disk inode, superblock, directory-entry, magic, and layout constants exposed for tools that inspect or build Minix filesystems. The leading source comment describes: The minix filesystem constants/structures.

## Important APIs/Data Structures
Exported structs include `minix_inode`, `minix2_inode`, `minix_super_block`, `minix3_super_block`, `minix_dir_entry`, `minix3_dir_entry`. The header exports 8 object-like macros and 0 function-like helper macros; dominant macro families are `MINIX2_LINK` (1), `MINIX_ERROR` (1), `MINIX_I` (1), `MINIX_INODES` (1), `MINIX_LINK` (1), `MINIX_ROOT` (1), `MINIX_VALID` (1), `MINIX_Z` (1). Representative macros: `MINIX_ROOT_INO` = `1`, `MINIX_LINK_MAX` = `250`, `MINIX2_LINK_MAX` = `65530`, `MINIX_I_MAP_SLOTS` = `8`, `MINIX_Z_MAP_SLOTS` = `64`, `MINIX_VALID_FS` = `0x0001`, `MINIX_ERROR_FS` = `0x0002`, `MINIX_INODES_PER_BLOCK` = `((BLOCK_SIZE)/(sizeof (struct minix_inode)))`.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It includes `<linux/types.h>`, `<linux/magic.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include filesystem utilities, ioctl callers, boot-sector parsers, and kernel filesystem code that must agree on on-disk or ioctl layouts. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
On-disk structures and ioctl layouts must remain byte-stable; host endianness, packed timestamps, and legacy magic values are common parser hazards. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include filesystem utility builds, ioctl tests, and image/parser tests that verify structure sizes and legacy magic values. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/minix_fs.h_research.md`; no checklist state is modified.
