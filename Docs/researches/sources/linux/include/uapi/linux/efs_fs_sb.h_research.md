# Research: sources/linux/include/uapi/linux/efs_fs_sb.h

## Purpose
This header defines SGI EFS filesystem superblock structures and constants used by Linux EFS code and any userspace tooling that needs to inspect EFS metadata.

## Important APIs/data structures
It defines EFS magic numbers `EFS_MAGIC` and `EFS_NEWMAGIC`, `IS_EFS_MAGIC()`, the superblock block number, and root inode number. `struct efs_super` describes the on-disk big-endian superblock with filesystem size, cylinder group layout, geometry, free counts, bitmap location, replicated superblock location, names, spare bytes, and checksum. `struct efs_sb_info` stores an in-memory summary using host-sized fields.

## Control flow
A filesystem reader locates the superblock, checks the magic with `IS_EFS_MAGIC()`, decodes big-endian on-disk fields from `struct efs_super`, and derives in-memory mount or inspection state in `struct efs_sb_info`.

## Dependencies
The header includes `linux/types.h` and `linux/magic.h`. On-disk fields use `__be16` and `__be32`, so callers must handle endian conversion explicitly.

## Integration points
It integrates with the Linux EFS filesystem implementation and disk inspection or recovery tools that parse EFS volumes. The magic definitions can also integrate with generic filesystem type detection.

## Risks
The on-disk and in-memory structures are different; treating `struct efs_super` values as native endian will produce incorrect sizes and counts. The spare bytes are documented as needing to be zero, which matters for validation and image generation.

## Test/build signals
Build tests should confirm endian types are available. Parser tests should load sample old and new magic superblocks, verify endian conversions, reject invalid magic values, and check checksum/free-count interpretation.
