# Research: sources/linux/fs/quota/quotaio_v2.h

## Purpose
`quotaio_v2.h` defines the on-disk headers, magics, versions, record layouts, and offsets for VFS quota format v2.

## Important APIs/data structures
The header defines `V2_INITQMAGICS` for user, group, and project quotas; `V2_INITQVERSIONS`; `struct v2_disk_dqheader`; `struct v2r0_disk_dqblk`; `struct v2r1_disk_dqblk`; `struct v2_disk_dqinfo`; `V2_DQINFOOFF`; and `V2_DQBLKSIZE_BITS`. Revision 0 uses 32-bit inode/block limits with 64-bit current space and timers; revision 1 uses 64-bit limits and counts.

## Control flow
The header is declarative. `quota_v2.c` reads `v2_disk_dqheader` at offset zero, reads `v2_disk_dqinfo` at `V2_DQINFOOFF`, then uses revision-specific leaf record structures through `quota_tree.c`.

## Dependencies
It depends on `linux/types.h` and `linux/quota.h`. The little-endian fields require explicit conversion in format code.

## Integration points
`quota_v2.c` uses these definitions to validate quota files and convert records. `quota_v1.c` also has a local v2 header/magic check to refuse new-format files when old format is requested.

## Risks
This is an on-disk ABI. Magics, versions, offsets, block-size bits, and field widths must not change without a migration story. v2r0 and v2r1 have different maximum representable limits, so conversion code must choose the correct layout based on header version.

## Test/build signals
Build coverage is inclusion by v2 quota format support. Runtime signals include mounting user/group/project v2 quota files, rejecting bad magics or unsupported versions, preserving info headers, and testing v2r0/v2r1 limit conversion boundaries.
