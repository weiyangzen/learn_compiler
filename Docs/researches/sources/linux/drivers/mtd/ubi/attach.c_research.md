# Research: sources/linux/drivers/mtd/ubi/attach.c

## Purpose
This file implements UBI attachment and flash scanning. It reads EC and VID headers across an MTD device, classifies physical eraseblocks, builds attach-time volume/LEB metadata, handles duplicate LEB resolution, detects empty/non-UBI/corrupted media, and passes the resulting state to volume table, wear-leveling, and EBA initialization.

## Important APIs/data structures
The central structure is `struct ubi_attach_info`, which owns volume RB-trees plus `free`, `erase`, `corr`, `alien`, and `fastmap` PEB lists. Volumes are represented by `struct ubi_ainf_volume`; physical eraseblocks and LEB mappings by `struct ubi_ainf_peb`. Important APIs include `ubi_alloc_aeb()`, `ubi_free_aeb()`, `ubi_add_to_av()`, `ubi_add_av()`, `ubi_find_av()`, `ubi_remove_av()`, `ubi_early_get_peb()`, `ubi_compare_lebs()`, and `ubi_attach()`.

## Control flow
`ubi_attach()` allocates attach info, optionally attempts Fastmap attach, otherwise performs `scan_all()`. `scan_peb()` skips bad PEBs, reads EC headers, handles empty or corrupted EC states, reads VID headers, classifies corrupted/empty/free/erase/alien/internal/Fastmap PEBs, and inserts valid volume LEBs via `ubi_add_to_av()`. Duplicate LEBs are resolved with `ubi_compare_lebs()`, using sequence numbers and data CRC when copy flags are set. After scanning, `late_analysis()` detects empty media or excessive corruption, mean erase counters are filled in, self-checks run when debug is enabled, and `ubi_attach()` initializes volume table, wear-leveling, and EBA.

## Dependencies
The file depends on UBI IO routines, VID buffer allocation, EC/VID header formats, CRC32, RB-tree/list primitives, MTD ECC error helpers, Fastmap APIs when configured, wear-leveling, EBA, and volume table initialization.

## Integration points
Attachment is the gateway from raw MTD media to a live `ubi_device`. Its attach info is consumed by `ubi_read_volume_table()`, `ubi_wl_init()`, and `ubi_eba_init()`. Fastmap paths reuse `scan_peb()` for initial PEBs and can fall back to full scanning. `ubi_early_get_peb()` provides early free PEB allocation before wear-leveling is initialized.

## Risks
Corruption classification intentionally guesses between power-cut damage and unexpected corruption; wrong classification can either erase recoverable data or preserve unusable PEBs. Duplicate LEB handling depends on monotonically distinct sequence numbers and valid CRCs. Mean erase counter substitution for unknown ECs affects wear-leveling history. Fastmap fallback logic must avoid attaching from stale or partially corrupted Fastmap metadata.

## Test/build signals
Build varies with `CONFIG_MTD_UBI_FASTMAP`. Runtime success logs scanning completion or Fastmap attach, sets good/bad/corrupt PEB counts, and reaches volume table, WL, and EBA init. Failure signals include bad image sequence numbers, inconsistent VID headers, too many corrupted PEBs, unsupported old duplicate LEB formats, no free eraseblocks, and debug self-check dumps.
