# Research: sources/linux/drivers/mmc/core/quirks.h

## Purpose
`quirks.h` centralizes SD, MMC/eMMC block, EXT_CSD, and SDIO fixup tables plus the matching routine that applies vendor/card-specific workarounds. It is included by core card initialization paths to compensate for known broken devices.

## Important APIs and Data Structures
- Fixup tables include `mmc_sd_fixups[]`, `mmc_blk_fixups[]`, `mmc_ext_csd_fixups[]`, `sdio_fixup_methods[]`, and `sdio_card_init_methods[]`.
- `mmc_fixup_device(struct mmc_card *card, const struct mmc_fixup *table)` scans a table and invokes matching `vendor_fixup` callbacks.
- `mmc_fixup_of_compatible_match()` checks child OF nodes for compatible-string-gated fixups.
- Entries are built with macros such as `MMC_FIXUP`, `_FIXUP_EXT`, `MMC_FIXUP_EXT_CSD_REV`, `SDIO_FIXUP`, and `SDIO_FIXUP_COMPATIBLE`.

## Control Flow
- Fixup application computes `cid_rev_card(card)`, then for each table entry checks manufacturer ID, OEM ID, product name, SDIO CIS IDs, EXT_CSD revision, revision range, optional OF compatible, CID year, and CID month.
- When all filters match, it logs the callback and calls `f->vendor_fixup(card, f->data)`.
- Tables end with `END_FIXUP`.

## Dependencies
- Includes OF support and SDIO ID definitions.
- Depends on `card.h` for `struct mmc_fixup`, card helpers, quirk setters, and CID revision helpers.
- Consumed by `mmc.c`, SD, SDIO, and block initialization code that selects the appropriate table.

## Integration Points
- EXT_CSD fixups are applied after EXT_CSD revision is decoded in `mmc_decode_ext_csd()`.
- SD and MMC block fixups influence discard, CMD23, secure erase/trim, cache flush, HPI, MDT, tuning, poweroff notify, and SDIO behavior.
- OF-compatible fixups allow board/device-tree-specific SDIO handling before normal function probing.

## Risks
- Fixup matching is highly specific; wrong manufacturer/OEM/name/date/revision filters can disable features on good devices or miss broken devices.
- Some quirks protect data integrity, especially secure erase/trim and cache flush workarounds.
- Tables are header-local static arrays, so inclusion and `__maybe_unused` usage must stay aligned with compile configurations.
- CID production-date adjustments in `mmc.c` can affect year/month matching if ordering changes.

## Test and Build Signals
- Build requires fixup macros and quirk callback declarations from `card.h`.
- Runtime signals are device-specific debug logs from `mmc_fixup_device()` and changed card flags/features.
- Regression testing should cover known affected cards or emulated CID/EXT_CSD combinations for table matching.
