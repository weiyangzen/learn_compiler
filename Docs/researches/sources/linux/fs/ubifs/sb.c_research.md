# Research: sources/linux/fs/ubifs/sb.c

## Purpose
`sb.c` owns UBIFS superblock handling. It can format an empty UBI volume with a default UBIFS layout, read and validate an existing superblock, authenticate it when authentication is configured, write superblock updates, run one-time free-space fixup, and enable the on-flash encryption flag.

The file treats the superblock as mostly immutable during normal UBIFS operation. Runtime writes are limited to controlled feature/state updates such as automatic resize, space-fixup completion, authentication HMAC conversion, and encryption enablement.

## Important APIs and Data Structures
- `create_default_filesystem(struct ubifs_info *c)` builds a minimal filesystem on an empty volume: superblock, two master nodes, root index node, root inode, LPT, and initial commit-start node.
- `ubifs_read_superblock(struct ubifs_info *c)` reads `UBIFS_SB_LNUM:0`, fills geometry and feature fields in `struct ubifs_info`, authenticates the superblock, handles auto-resize, calculates area boundaries, and calls `validate_sb()`.
- `ubifs_write_sb_node(struct ubifs_info *c, struct ubifs_sb_node *sup)` prepares HMAC/CRC metadata and atomically rewrites LEB 0 with `ubifs_leb_change()`.
- `ubifs_fixup_free_space(struct ubifs_info *c)` performs first writable mount free-space remapping for images created with `UBIFS_FLG_SPACE_FIXUP`.
- `ubifs_enable_encryption(struct ubifs_info *c)` sets `UBIFS_FLG_ENCRYPTION` after checking build support, read-only state, and on-flash format version.
- Key structures are `struct ubifs_sb_node`, `struct ubifs_mst_node`, `struct ubifs_idx_node`, `struct ubifs_ino_node`, `struct ubifs_cs_node`, and the central `struct ubifs_info`.

## Control Flow
An empty volume enters `ubifs_read_superblock()`, which calls `create_default_filesystem()`. That path computes default journal/log/orphan/LPT/main-area geometry, creates the default LPT, allocates aligned node buffers, populates the superblock and master-node fields, writes the root inode and root index node, hashes branches, writes both master nodes, and writes an initial commit-start node.

For an existing volume, `ubifs_read_superblock()` reads the superblock node, stores it in `c->sup_node`, checks format compatibility, maps the key hash and key format to in-memory helpers, copies geometry and feature flags into `c`, authenticates the superblock, applies auto-resize when the UBI volume is larger than the recorded UBIFS size, derives log/LPT/orphan/main area ranges, and then validates consistency in `validate_sb()`.

Free-space fixup walks master, log, LPT, orphan, and main areas. `fixup_leb()` either unmaps fully empty LEBs or rewrites the used prefix so remaining free min-I/O units are truly erased. After successful fixup, the space-fixup flag is cleared in memory and `c->superblock_need_write` is set for the mount path to persist.

Encryption enablement is a direct superblock flag update: reject unsupported or read-only cases, require format version 5 or newer, set `UBIFS_FLG_ENCRYPTION`, write the superblock immediately, and update `c->encrypted` only after success.

## Dependencies
This file depends on the UBIFS I/O layer (`ubifs_read_node`, `ubifs_write_node`, `ubifs_leb_change`, `ubifs_leb_read`, `ubifs_leb_unmap`), node preparation and hashing helpers (`ubifs_prepare_node_hmac`, `ubifs_node_calc_hash`, `ubifs_copy_hash`), authentication helpers (`ubifs_hmac_wkm`, `ubifs_check_hmac`, `ubifs_node_verify_hmac`, `ubifs_sb_verify_signature`), LPT creation and lookup helpers, key helpers, compressor availability checks, and UBI volume information already stored in `c->vi`.

It also uses kernel UUID, time, allocation, endian, and namespace ID helpers.

## Integration Points
`super.c` calls `ubifs_read_superblock()` during `mount_ubifs()` after early constants and authentication setup, then calls `init_constants_sb()` using the geometry established here. The mount path later persists `c->superblock_need_write` through `ubifs_write_sb_node()`.

The LPT and lprops subsystems are involved in initial formatting and space fixup. Authentication setup in `super.c` must happen before authenticated superblock creation or verification. Encryption code outside this file relies on `ubifs_enable_encryption()` to mark the filesystem as encryption-capable on disk.

## Risks
- Geometry calculations in `create_default_filesystem()` are foundational; mistakes can overlap log, LPT, orphan, and main areas or make recovery impossible.
- `validate_sb()` rejects many malformed fields, but any missing validation can turn corrupted superblock input into unsafe area boundaries or allocation sizes.
- Authentication mode mismatch is fatal; incorrect HMAC/signature handling can either reject valid images or mount tampered ones.
- Auto-resize mutates `c->leb_cnt` and `sup->leb_cnt` before the superblock write is persisted; error paths must preserve recoverability.
- Free-space fixup rewrites many LEBs on first writable mount. Interruptions rely on the flag remaining set until the superblock update is written.
- `ubifs_enable_encryption()` writes the superblock immediately; failures must leave `c->encrypted` unchanged.

## Test and Build Signals
- Build-time coverage comes from compiling with combinations of `CONFIG_UBIFS_FS_AUTHENTICATION` and `CONFIG_FS_ENCRYPTION`.
- Mount tests should cover empty-volume formatting, read-only empty-volume rejection, existing-volume validation, auto-resize, unsupported future format handling, and format versions below 3.
- Authentication tests should cover unauthenticated mount, missing key on authenticated image, wrong key, HMAC-authenticated superblock, and offline signature verification.
- Space-fixup tests should verify the flag clears only after successful rewriting and persists after remount.
- Encryption tests should verify `-EOPNOTSUPP`, `-EROFS`, old format rejection, idempotent enable, and successful flag persistence.
