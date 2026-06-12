# Research: sources/linux/include/uapi/linux/nilfs2_ondisk.h

## Purpose
This header defines NILFS2 on-disk format structures and constants that must be shared between the kernel and user-space filesystem tools. It describes superblocks, inodes, super roots, directory entries, segment summaries, block mapping metadata, DAT entries, checkpoints, and segment usage records.

## Important APIs/data structures
The file is centered on fixed-layout little-endian disk structures:

- `struct nilfs_inode` stores block count, size, timestamps, ownership, mode, link count, flags, built-in block map entries, xattr pointer, and generation.
- `struct nilfs_super_root` stores a checksum, size, flags, nongc timestamp, and root metadata file inodes for DAT, checkpoint file, and segment usage file.
- `struct nilfs_super_block` stores revision, magic, checksum inputs, block geometry, segment counts, last checkpoint and segment state, free block count, timestamps, mount/error state, inode and metadata entry sizes, UUID, volume name, commit tuning, and feature masks.
- `struct nilfs_dir_entry` follows an ext2-like directory entry layout with inode, record length, name length, file type, and filename.
- `struct nilfs_segment_summary`, `struct nilfs_finfo`, `union nilfs_binfo`, `struct nilfs_binfo_v`, and `struct nilfs_binfo_dat` describe log segment summaries and per-block metadata.
- `struct nilfs_btree_node` and `struct nilfs_direct_node` define block mapping node headers.
- `struct nilfs_dat_entry` maps virtual blocks to disk blocks across checkpoint ranges.
- `struct nilfs_checkpoint`, `struct nilfs_cpfile_header`, `struct nilfs_segment_usage`, and `struct nilfs_sufile_header` define checkpoint and segment usage metadata files.

Constants define inode numbers, superblock offsets, block size bounds, segment size minimums, directory record alignment, feature support masks, mount/error flags, segment summary flags, B-tree levels, checkpoint flags, and segment usage flags.

## Control flow
There is no full algorithm in this header, but the inline helpers mutate and test little-endian flag fields for checkpoints and segment usage records. Disk parsing flow is implied: locate the primary superblock at `NILFS_SB_OFFSET_BYTES`, optionally locate the secondary superblock with `NILFS_SB2_OFFSET_BYTES(devsize)`, validate magic/checksum/feature fields, read the super root, then interpret root metadata inodes for DAT, checkpoint file, and segment usage file. Segment recovery or scanning reads `nilfs_segment_summary` headers, then follows file and block information arrays.

Checkpoint and segment usage helper macros convert between CPU and little-endian order before setting, clearing, or testing flags. Directory iteration uses `NILFS_DIR_REC_LEN()` and the record length fields to move through directory blocks.

## Dependencies
The header includes `<linux/types.h>` for UAPI integer types, `<linux/magic.h>` for filesystem magic definitions, and `<asm/byteorder.h>` for endian conversion helpers used by inline flag functions. It is related to `nilfs2_api.h`, which exposes ioctl views of checkpoint and segment state, while this file preserves the raw disk layout.

## Integration points
Kernel NILFS2 mount, recovery, cleaner, checkpoint, directory, and block mapping code interpret these structures directly from disk. User-space tools such as filesystem checkers, dumpers, formatters, and recovery utilities must use the same constants and layouts to remain compatible with existing NILFS2 volumes.

The root metadata files are a key integration point: `NILFS_ROOT_METADATA_FILE()` identifies DAT, checkpoint file, and segment usage file inodes stored in the super root rather than in the normal ifile. The comments around `struct nilfs_checkpoint` explicitly protect the byte offset of `cp_ifile_inode`, making it an ABI and disk-format compatibility anchor.

## Risks
This file is disk-format ABI, so layout changes are high risk. Field order, endian type, padding, minimum sizes, and offset macros must remain stable for existing volumes. The `s_volume_name` field is marked `__kernel_nonstring`, so code must not assume NUL termination. Feature masks control mount compatibility; mishandling unknown incompatible features can cause unsafe mounts. Directory record length calculations must preserve 8-byte alignment and reject malformed lengths to avoid corrupt traversal.

Endian conversion is another risk. On-disk fields are mostly `__le*`, while some padding or byte arrays are raw. Inline helpers correctly convert flag fields; direct consumers need the same discipline for every multi-byte disk field.

## Test/build signals
Build signals include successful compilation in kernel and user-space tooling contexts with endian helpers available. Format tests should verify structure sizes, key offsets such as `NILFS_SB_BYTES`, `NILFS_SR_*_OFFSET()`, and `NILFS_CPFILE_FIRST_CHECKPOINT_OFFSET`, superblock placement, directory record sizing, and helper behavior on little-endian flag fields. Runtime filesystem tests should mount, recover, checkpoint, snapshot, clean, and inspect NILFS2 images created with supported revisions and should reject images with invalid checksums, unsupported incompatible features, malformed directory entries, or inconsistent segment summaries.
