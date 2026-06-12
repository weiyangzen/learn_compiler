# Research: sources/linux/drivers/mtd/nand/raw/nand_esmt.c

## Purpose

`nand_esmt.c` provides ESMT manufacturer-specific raw NAND behavior. It decodes ESMT SLC ECC requirements from the extended ID and widens bad-block-marker scanning locations for known ESMT marker placement variation.

## Important APIs/Data Structures

- `esmt_nand_decode_id()` is the manufacturer `detect` hook.
- `esmt_nand_init()` is the manufacturer `init` hook.
- `esmt_nand_manuf_ops` exports the hook table consumed by the manufacturer descriptor in `nand_ids.c`.
- `struct nand_ecc_props` carries the decoded ECC requirement into `nanddev_set_ecc_requirements()`.

## Control Flow

During non-ONFI/non-JEDEC manufacturer detection, `esmt_nand_decode_id()` first delegates geometry decoding to `nand_decode_ext_id()`. If the chip is SLC and at least five ID bytes are available, it interprets the low two bits of ID byte 4 as ECC strength over 512-byte steps: `0` means 4-bit, `1` means 2-bit, and `2` means 1-bit. An unrecognized value warns and clears the step size.

During scan tail, `esmt_nand_init()` checks SLC status and sets `NAND_BBM_FIRSTPAGE`, `NAND_BBM_SECONDPAGE`, and `NAND_BBM_LASTPAGE` so bad-block scanning checks all three common marker locations.

## Dependencies

- Depends on `nand_decode_ext_id()`, `nand_is_slc()`, `nanddev_set_ecc_requirements()`, and raw NAND option bits from `internals.h`/`rawnand.h`.
- Integrated through `NAND_MFR_ESMT` in the manufacturer descriptor table.

## Integration Points

- The ECC requirement set here feeds the generic ECC selection and strength sanity checks in `nand_base.c`.
- The BBM options feed `nand_bbm_get_next_page()` and BBT scanning in `nand_bbt.c`.
- This file has no standalone module registration; it is compiled as part of the raw NAND core object set.

## Risks

- Only SLC chips get the ESMT-specific ECC decode and widened BBM scanning; if a future ESMT non-SLC part needs similar handling, it will fall through.
- The ECC mapping depends on ID byte 4 semantics and only handles three encodings.
- Wider BBM scanning is conservative, but any page-location option affects factory bad-block detection and therefore BBT creation.

## Test/Build Signals

- Build should confirm `esmt_nand_manuf_ops` resolves from `nand_ids.c`.
- Probe an ESMT SLC part and verify the reported ECC requirement matches the fifth ID byte.
- BBT scan logs should reflect factory bad blocks found when markers are on first, second, or last page of a block.
