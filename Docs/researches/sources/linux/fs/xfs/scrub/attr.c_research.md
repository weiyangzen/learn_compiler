# Research: sources/linux/fs/xfs/scrub/attr.c

## Purpose
This file scrubs inode extended attribute metadata. It validates shortform and leaf-format attribute structures, verifies free/used byte maps, confirms hashes and namespaces, and looks up each attribute through the normal attr lookup path.

## Important APIs and Data Structures
- `xchk_setup_xattr` prepares xattr scrub and repair setup.
- `xchk_setup_xattr_buf` allocates reusable bitmaps, name storage, and value storage in `struct xchk_xattr_buf`.
- `xchk_xattr_set_map` marks byte ranges in leaf/shortform maps and detects overlap or out-of-bounds use.
- `xchk_xattr` is the main scrub entry point.
- `xchk_xattr_actor`, `xchk_xattr_block`, `xchk_xattr_rec`, and `xchk_xattr_check_sf` perform the detailed checks.

## Control Flow
Setup may create repair tempfile state, allocates worst-case buffers on retry, and locks inode contents. Scrub first allocates xattr buffers, then checks physical format: shortform attrs are scanned linearly with byte-map overlap detection, while leaf/btree attrs are walked through the dabtree scrubber and each leaf block is checked once. If structure checks pass, it walks every xattr name and performs `xfs_attr_get_ilocked` to prove the hash lookup and remote value retrieval path works.

## Dependencies
The file depends on XFS attr leaf/shortform format helpers, dabtree scrub, listxattr walking, parent pointer validation, inode locking and transaction context, and repair setup from `attr_repair.c`.

## Integration Points
`attr_repair.c` reuses `xchk_setup_xattr_buf` and `xchk_xattr_set_map` for salvage. Bmap scrub validates attr fork block mappings separately in `bmap.c`; this file validates the attr contents inside those mappings.

## Risks
Memory pressure can force `-EDEADLOCK` so scrub retries with larger buffers. Parent-pointer attrs require value validation. The leaf free map and used map are byte-level checks, so malformed offsets can cascade into corruption marking. Remote value lookup can surface buffer or checksum errors separate from leaf structure.

## Test and Build Signals
Signals include shortform attr overlap detection, leaf free/used map conflicts, hash mismatch detection, incomplete attr preen, parent pointer validation, and retry behavior after buffer allocation failure. Build coverage needs attr, parent pointer, dabtree scrub, and online repair conditionals.
