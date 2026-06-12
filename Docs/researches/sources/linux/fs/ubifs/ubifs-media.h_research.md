# Research: sources/linux/fs/ubifs/ubifs-media.h

## Purpose
`ubifs-media.h` is the UBIFS on-flash format contract. It defines the node magic, format and compatibility versions, logical eraseblock layout constants, key and node type identifiers, compression and inode flags, and all packed structures that are persisted on flash. Code that reads, writes, replays, authenticates, or validates UBIFS media depends on this header for byte layout and size constraints.

## Important APIs/Data Structures
- Constants: `UBIFS_NODE_MAGIC`, `UBIFS_FORMAT_VERSION`, `UBIFS_RO_COMPAT_VERSION`, `UBIFS_BLOCK_SIZE`, `UBIFS_MAX_NLEN`, `UBIFS_MAX_INO_DATA`, and minimum LEB counts define filesystem geometry and compatibility limits.
- Key and node enums: `UBIFS_INO_KEY`, `UBIFS_DATA_KEY`, `UBIFS_DENT_KEY`, `UBIFS_XENT_KEY`, and node types from `UBIFS_INO_NODE` through `UBIFS_SIG_NODE` couple keyed node classes to TNC indexing and journal parsing.
- On-flash nodes: `struct ubifs_ch`, `ubifs_ino_node`, `ubifs_dent_node`, `ubifs_data_node`, `ubifs_trun_node`, `ubifs_sb_node`, `ubifs_mst_node`, `ubifs_ref_node`, `ubifs_idx_node`, `ubifs_auth_node`, `ubifs_sig_node`, and `ubifs_orph_node`.
- Feature flags: inode flags such as `UBIFS_XATTR_FL` and `UBIFS_CRYPT_FL`, superblock flags such as `UBIFS_FLG_ENCRYPTION` and `UBIFS_FLG_AUTHENTICATION`, and compression identifiers including LZO, zlib, and zstd.
- Size macros: `UBIFS_*_NODE_SZ`, `UBIFS_MAX_*_NODE_SZ`, `UBIFS_XENT_NODE_SZ`, `UBIFS_MAX_HASH_LEN`, and `UBIFS_MAX_HMAC_LEN` define allocation, validation, and authentication buffer sizes.

## Control Flow
This header does not execute control flow. Its definitions shape runtime flow elsewhere: scan and recovery code identify every node through `struct ubifs_ch`, TNC and journal paths interpret keyed nodes through the key/node enums, mount reads `ubifs_sb_node` and `ubifs_mst_node` before locating log, LPT, orphan, and main areas, and authenticated mounts consume hash/HMAC fields embedded in superblock, master, branch, auth, and signature nodes.

## Dependencies
The file relies on kernel fixed-width endian types and packed structure semantics supplied by included kernel headers in users such as `ubifs.h`. It is included directly by `ubifs.h`, which then exposes these media definitions to the rest of UBIFS.

## Integration Points
- UBIFS core state in `ubifs.h` stores parsed superblock/master fields that correspond directly to `ubifs_sb_node` and `ubifs_mst_node`.
- Xattr code uses `UBIFS_XATTR_NAME_ENCRYPTION_CONTEXT`, `UBIFS_XATTR_FL`, `UBIFS_CRYPT_FL`, `UBIFS_MAX_NLEN`, and `UBIFS_MAX_INO_DATA`.
- Journal, scan, replay, recovery, LPT, and TNC code all depend on the node type, key type, node size, and packed layout definitions.
- mkfs/fsck style tools must match these structures exactly to remain media-compatible.

## Risks
- Any field reordering, size change, enum renumbering, or packing change is an on-flash format change and can break existing volumes.
- The comments explicitly call out padding fields that must stay zeroed by companion helpers; changing those fields without updating zeroing and validation logic risks false corruption reports or leaking stale data.
- The node type values must remain low and contiguous because arrays are indexed by them.
- Authentication and encryption fields reserve fixed maximum sizes; algorithm changes must respect these media limits or require a format update.

## Test/Build Signals
- Build coverage is through `CONFIG_UBIFS_FS`; this header must compile cleanly for all UBIFS configurations, including encryption and authentication combinations.
- Runtime signals include mounting old and current format images, replaying journals, validating node CRCs, and mounting authenticated/encrypted images.
- ABI-sensitive changes should be validated with on-flash image compatibility tests and structure-size checks, not just compilation.
