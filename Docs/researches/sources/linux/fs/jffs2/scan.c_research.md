# Research: sources/linux/fs/jffs2/scan.c

## Purpose
`scan.c` performs mount-time eraseblock scanning. It classifies blocks, builds initial raw-node refs and inode caches, validates node headers and lightweight node metadata, collects summary information for partially used blocks, and seeds GC list membership.

## Important APIs And Data Structures
- Public APIs: `jffs2_scan_medium()`, `jffs2_scan_classify_jeb()`, `jffs2_scan_make_ino_cache()`, and `jffs2_rotate_lists()`.
- Core helpers: `jffs2_scan_eraseblock()`, `jffs2_scan_inode_node()`, `jffs2_scan_dirent_node()`, optional xattr scan helpers, `jffs2_fill_scan_buf()`, and `file_dirty()`.
- Uses block states from `summary.h`: `BLK_STATE_ALLFF`, `CLEAN`, `PARTDIRTY`, `CLEANMARKER`, `ALLDIRTY`, and `BADBLOCK`.

## Control Flow
`jffs2_scan_medium()` tries to map the whole MTD with `mtd_point()`, otherwise allocates a read buffer. It optionally allocates a temporary summary collector, scans every eraseblock, then moves each block to the appropriate list: free, clean, dirty, very dirty, erase pending, or bad.

`jffs2_scan_eraseblock()` first checks NAND OOB cleanmarkers when write buffering is enabled. If summary support is active, it looks for a summary marker at the end of the eraseblock and calls `jffs2_sum_scan_sumnode()`; a nonzero block classification from summary avoids a full scan.

The full scan reads initial bytes, detects erased regions, validates magic, header CRC, total length, and accurate bits, then dispatches inode, dirent, xattr, xref, cleanmarker, padding, and unknown-compatible nodes. Invalid or obsolete ranges become dirty space. Valid inode nodes are linked as `REF_UNCHECKED`; valid dirents get full-dirent scan entries and raw refs with a state derived from dirent content.

After scanning, the block is classified by current used/unchecked/dirty/free accounting. Part-dirty blocks with enough free space may become `c->nextblock`; others are filed dirty.

## Dependencies
- Includes `nodelist.h`, `summary.h`, and `debug.h`.
- Uses `jffs2_flash_read()`, `jffs2_link_node_ref()`, `jffs2_scan_dirty_space()`, raw-node ref preallocation, inode-cache helpers, and full-dirent allocation.
- Optional summary collection calls `jffs2_sum_add_*_mem()` and `jffs2_sum_move_collected()`.
- Optional NAND paths call OOB helpers from `wbuf.c`.

## Integration Points
- Feeds `readinode.c` with inode caches and raw-node lists for later full CRC validation.
- Feeds `nodemgmt.c` by initializing eraseblock lists and `c->nextblock`.
- Works with `summary.c` as both a producer of summary data during fallback scans and a consumer of summary fast-path results.
- Xattr scan entries are later finalized by the xattr subsystem.

## Risks
- The scanner intentionally defers data CRC validation for inode nodes, so later read/check paths must handle `REF_UNCHECKED` correctly.
- Bad or unsupported summary data must restore accounting before falling back to a full scan; stale counters would misclassify blocks.
- Empty-flash detection scans only bounded regions before declaring a block empty or cleanmarker-only, so cleanmarker and OOB handling must match device type.
- Unknown compatible nodes disable summary collection or force read-only/error behavior depending on compatibility bits.
- `pseudo_random` is used to rotate lists; it is not security randomness, only wear-spreading entropy.

## Test And Build Signals
- Test images should include empty blocks, cleanmarker-only blocks, valid/invalid inode and dirent CRCs, obsolete nodes, padding, old/wrong magic, summary blocks, and bad NAND blocks.
- Build coverage should include `CONFIG_JFFS2_SUMMARY`, `CONFIG_JFFS2_FS_WRITEBUFFER`, and `CONFIG_JFFS2_FS_XATTR`.
- Runtime signals include noisy magic/CRC notices, cowardly-refuse-to-erase protection when no valid nodes exist, and accounting paranoia checks after each block scan.
