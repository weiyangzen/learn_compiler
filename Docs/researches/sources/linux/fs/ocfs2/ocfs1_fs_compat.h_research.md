# Research: sources/linux/fs/ocfs2/ocfs1_fs_compat.h

## Purpose
`ocfs1_fs_compat.h` defines legacy OCFS1 volume header and label structures that OCFS2 writes into the first two sectors of an OCFS2 volume. These headers are intentionally valid enough for OCFS1 detection but represent an unmountable OCFS1 volume so older OCFS1 tooling fails cleanly rather than misinterpreting the device.

## Important APIs/Data Structures
- `OCFS1_MAX_*` constants define fixed field sizes for signatures, mount points, volume IDs, labels, and cluster names.
- `OCFS1_MAJOR_VERSION`, `OCFS1_MINOR_VERSION`, and `OCFS1_VOLUME_SIGNATURE` describe the compatibility identity.
- `struct ocfs1_vol_disk_hdr` models the sector-0 OCFS1 superblock-style header, including version, signature, offsets, sizes, cluster sizing, node counts, and mount flags.
- `struct ocfs1_disk_lock` models the embedded disk lock fields used in the old format.
- `struct ocfs1_vol_label` models the sector-1 label block with disk lock, label, volume ID, and cluster name fields.

## Control Flow
This header contains no executable code. The intended flow is external: OCFS2 volume creation code can populate sector 0 with `ocfs1_vol_disk_hdr` and sector 1 with `ocfs1_vol_label`; OCFS1 readers then recognize the signature/version and reject the volume without mounting it as a valid OCFS1 filesystem.

## Dependencies
The file depends only on fixed-width kernel integer typedefs such as `__u8`, `__u16`, `__u32`, `__u64`, and `__s32`. It is independent of the rest of OCFS2 runtime state.

## Integration Points
- Integrated with OCFS2 formatting/volume initialization paths that lay out disk headers before the OCFS2 superblock at block 2.
- Complements `ocfs2_fs.h`, which documents that an OCFS2 volume begins with two OCFS1-compatible sectors followed by the OCFS2 superblock.

## Risks
- These are disk-format compatibility structures; field sizes and ordering cannot be casually changed without breaking legacy detection semantics.
- The explicit padding in `struct ocfs1_disk_lock` preserves alignment. Removing or changing it could alter structure layout.
- Consumers must write these structures in the exact sectors expected by old OCFS1 code.

## Test/Build Signals
- Build signals are straightforward header compilation and structure availability to formatting code.
- Format validation signals include OCFS2 images with sector-0 and sector-1 compatibility records, OCFS2 superblock still located at `OCFS2_SUPER_BLOCK_BLKNO`, and legacy OCFS1 mount attempts cleanly refusing the volume.
