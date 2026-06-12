# Research: sources/linux/drivers/mtd/ubi/fastmap.c

## Purpose
`fastmap.c` implements UBI fastmap attach and update logic. Fastmap stores a compact on-flash snapshot of attach information so future attaches can avoid a full-media scan, while still scanning small PEB pools where changes may have occurred after the snapshot was written.

## Important APIs and Data Structures
- `ubi_calc_fm_size()` computes the rounded fastmap storage size for a device.
- `struct ubi_fastmap_layout` tracks fastmap PEBs, used-block count, pool maxima, and torture flags.
- On-flash fastmap structures include `ubi_fm_sb`, `ubi_fm_hdr`, `ubi_fm_scan_pool`, `ubi_fm_ec`, `ubi_fm_volhdr`, and `ubi_fm_eba`.
- Attach helpers include `add_aeb()`, `add_vol()`, `assign_aeb_to_av()`, `update_vol()`, `process_pool_aeb()`, `scan_pool()`, and `ubi_attach_fastmap()`.
- Public fastmap APIs include `ubi_scan_fastmap()`, `ubi_fastmap_init_checkmap()`, `ubi_fastmap_destroy_checkmap()`, and `ubi_update_fastmap()`.
- Debug helpers `init_seen()`, `set_seen()`, and `self_check_seen()` verify fastmap coverage when `chk_fastmap` is enabled.

## Control Flow
Fastmap attach starts with `ubi_scan_fastmap()`. It finds the newest anchor PEB in the fastmap list built by early scanning, clones possible fastmap blocks into the new attach info, reads the fastmap superblock, validates magic/version/block count/size, reads every fastmap block's EC and VID headers, validates image sequence and volume IDs, reads fastmap data into `ubi->fm_buf`, verifies the data CRC, and calls `ubi_attach_fastmap()`.

`ubi_attach_fastmap()` parses the raw fastmap buffer into attach information. It rebuilds free, used, scrub, and erase lists from recorded erase counters, rebuilds each volume and its EBA tree from fastmap volume headers and EBA arrays, scans the normal and wear-leveling pools to discover changes after the fastmap write, moves leftover used entries to erase, and verifies that fastmap accounted for every non-bad, non-fastmap PEB. On any structural inconsistency it returns `UBI_BAD_FASTMAP` so attach can fall back to full scan.

Pool scanning reads EC and VID headers for every pool PEB. Empty PEBs become free, non-empty PEBs are compared against existing volume mappings by sequence number, stale mappings are erased, and unexpected/damaged states invalidate the fastmap.

Fastmap update starts in `ubi_update_fastmap()`. It refills pools and locks fastmap/EBA/work state, exits early for read-only or disabled fastmap, allocates a new layout, obtains or reuses fastmap data PEBs and an anchor PEB, writes the serialized fastmap through `ubi_write_fastmap()`, unlocks, frees the old layout, and ensures a future anchor is available. On failure it writes an invalidating fastmap if possible or switches UBI to read-only mode.

`ubi_write_fastmap()` serializes current pool contents, WL free/used/protected/scrub/erase lists, and every volume's EBA entries into `ubi->fm_buf`, writes VID headers for the anchor and data fastmap volumes, computes and stores the data CRC, writes each fastmap data block, and publishes `ubi->fm`.

## Dependencies
This file depends on attach-info allocation helpers, low-level UBI I/O, CRC32, bitmap allocation, fastmap media format definitions, wear-leveling state and pool helpers from `fastmap-wl.c`, EBA descriptors from `eba.c`, and synchronization fields in `struct ubi_device`.

## Integration Points
- `build.c` allocates `ubi->fm_buf`, computes `ubi->fm_size`, enables/disables fastmap, and calls attach code that may invoke `ubi_scan_fastmap()`.
- `fastmap-wl.c` supplies fastmap PEB allocation, pool refill, anchor management, and returning old fastmap PEBs to wear-leveling.
- `eba.c` uses fastmap checkmaps to lazily validate mappings after fast attach, while `fastmap.c` serializes EBA entries when writing a new fastmap.
- Volume lifecycle notifications call `ubi_update_fastmap()` through `build.c`.
- Debugfs `chk_fastmap` enables self-checking of seen PEB coverage and EBA comparisons.

## Risks
- Fastmap parsing is boundary-sensitive: every position advance must stay within `ubi->fm_size`, and malformed media should fall back to full scan rather than trusting corrupt state.
- Pool scanning is the consistency bridge between a snapshot and later changes; missed non-empty pool PEBs can lose the newest LEB mapping.
- Update failure handling is delicate: if invalidation also fails, the code switches to read-only mode to avoid preserving an inconsistent old fastmap.
- The inspected source contains duplicated statements in a few error/control regions, such as repeated `continue` and repeated `ret = -ENOMEM`; these are build/review signals for this snapshot.
- Fastmap uses special internal volume IDs and `UBI_COMPAT_DELETE`; non-fastmap UBI implementations must delete these records safely.

## Test/Build Signals
- Tests should cover no-fastmap attach, valid fastmap attach, bad magic/version/CRC, bad pool PEB, bad image sequence, and fallback to full scan.
- Power-cut tests should interrupt fastmap writes at anchor, data VID, and data write phases, then verify attach either uses a valid older fastmap or falls back to full scan.
- Pool tests should mutate LEBs after writing fastmap and verify `scan_pool()` chooses the newest mapping by sequence number.
- Debug checks should enable `chk_fastmap` and compare fastmap attach state with full scan using `self_check_eba()` and seen-PEB checks.
