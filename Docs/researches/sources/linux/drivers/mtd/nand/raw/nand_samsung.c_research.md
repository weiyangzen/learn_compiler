# Research: sources/linux/drivers/mtd/nand/raw/nand_samsung.c

## Purpose

`nand_samsung.c` supplies Samsung-specific raw NAND manufacturer detection and initialization. It decodes Samsung extended ID formats, derives geometry and ECC requirements for selected SLC and MLC parts, applies Samsung large-page options, and sets bad-block-marker placement.

## Important APIs/Data Structures

- `samsung_nand_decode_id()` is the manufacturer `detect` hook.
- `samsung_nand_init()` is the manufacturer `init` hook.
- `samsung_nand_manuf_ops` exposes both hooks to the raw NAND core.
- The code updates `struct nand_memory_organization`, `struct mtd_info`, `struct nand_ecc_props`, and `chip->options`.

## Control Flow

Detection first checks for a six-byte Samsung MLC ID with a nonzero sixth byte. That path decodes page size from ID byte 3, OOB size from extended ID bitfields, eraseblock size from later extended bits, and ECC requirements from the high nibble of ID byte 4. ECC requirements below code 5 use powers of two per 512 bytes; codes 5 through 7 map to 24, 40, or 60 bits per 1024 bytes.

Other devices fall back to `nand_decode_ext_id()`. For SLC parts, the hook sets 1-bit ECC for known K9F4G08U0D IDs and disables subpage writes for K9F1G08U0E 21 nm parts identified by ID byte 4. It then stores ECC requirements through `nanddev_set_ecc_requirements()`.

Initialization adds Samsung large-page options for writes larger than 512 bytes, uses last-page bad-block markers for non-SLC chips, and first- plus second-page bad-block markers for SLC chips.

## Dependencies

The file depends only on `internals.h` and raw NAND core helpers. It uses `nand_is_slc()`, `nand_decode_ext_id()`, `nanddev_get_memorg()`, `nanddev_set_ecc_requirements()`, and MTD geometry fields.

## Integration Points

The generic manufacturer table invokes `samsung_nand_manuf_ops` after ID reads. The decoded geometry and ECC requirements feed the generic ECC engine selection and MTD registration paths. Bad-block-marker options influence bad-block scanning and placement used by the raw NAND core.

## Risks

Samsung ID decoding is format-specific. If newer devices reuse the same lengths with different bit layouts, the warning-only default OOB branch or incorrect ECC mapping could produce invalid geometry. The non-SLC bad-block-marker convention differs from SLC, so wrong SLC/MLC classification can affect bad-block handling. The subpage-write disablement is limited to a specific ID pattern and may miss related process variants.

## Test/Build Signals

Build signal is successful registration of `samsung_nand_manuf_ops`. Runtime signals include expected writesize/OOB/erasesize values after `nand_scan()`, correct ECC requirement reporting for six-byte Samsung IDs, `NAND_NO_SUBPAGE_WRITE` set on affected K9F1G08U0E devices, and correct bad-block-marker discovery on SLC versus non-SLC media.
