# Research: sources/linux/drivers/mtd/nand/raw/nand_ids.c

## Purpose

`nand_ids.c` is the static identification database for raw NAND. It lists known NAND devices, legacy and extended-ID device families, full-ID exceptions, default geometry/ECC metadata, and manufacturer descriptors with optional manufacturer operation hooks.

## Important APIs/Data Structures

- `nand_flash_ids[]` is the exported chip table consumed by detection in `nand_base.c`.
- Entries include full-ID matches for incompatible chips sharing device IDs, `LEGACY_ID_NAND()` entries for small-page legacy parts, and `EXTENDED_ID_NAND()` entries where geometry is decoded from extended ID bytes.
- `nand_manufacturer_descs[]` maps manufacturer IDs to human-readable names and optional `struct nand_manufacturer_ops`.
- `nand_get_manufacturer_desc()` returns a manufacturer descriptor for a manufacturer ID.
- Options such as `NAND_BUSWIDTH_16`, `NAND_NEED_READRDY`, `NAND_NEED_SCRAMBLING`, and `NAND_ECC_INFO()` encode behavior and ECC requirements used later by the core.

## Control Flow

`nand_detect()` reads the NAND ID and consults `nand_flash_ids[]`. Full-ID entries are tested first via `find_full_id_nand()` so chips with shared device IDs can be matched precisely. If no full-ID entry matches, detection searches legacy/extended entries by device ID. Entries with fixed page size are decoded directly, while entries with zero page/erase size trigger ONFI, JEDEC, or manufacturer-specific decoding.

Manufacturer lookup is independent of chip table matching: `nand_get_manufacturer_desc()` scans `nand_manufacturer_descs[]` for the first descriptor with the requested manufacturer ID. The returned descriptor controls manufacturer detect/init/cleanup/fixup hooks and log names.

## Dependencies

- Depends on constants, macros, and manufacturer-op declarations from `internals.h`.
- Manufacturer ops referenced include AMD/Spansion, ESMT, Hynix, Macronix, Micron, Samsung, SanDisk, Toshiba, and descriptors without custom ops for several other IDs.
- Uses Linux size macros from `<linux/sizes.h>`.

## Integration Points

- `nand_base.c` uses the table as the default ID table when no alternate table is supplied to `nand_scan_with_ids()`.
- Full-ID table entries directly populate memory organization, MTD page/OOB/erase sizes, options, ECC requirements, and model strings.
- Manufacturer descriptors connect this static table to manufacturer-specific files such as `nand_esmt.c` and `nand_hynix.c`.

## Risks

- Ordering is critical: full-ID exceptions must remain before generic device-ID entries or detection can choose a less-specific geometry.
- Incorrect OOB size, erase size, options, or ECC info in a full-ID entry propagates directly into ECC layout, BBT scanning, and erase/write offsets.
- Generic extended-ID entries intentionally rely on later decode logic, so a chip with incompatible extended-ID semantics may require a full-ID entry or manufacturer hook.
- Manufacturer IDs without ops fall back to generic behavior, which may be insufficient for vendor-specific ECC, read-retry, scrambling, or BBM rules.

## Test/Build Signals

- Build should catch missing manufacturer-op symbols referenced by `nand_manufacturer_descs[]`.
- Probe output from `nand_detect()` should confirm that specific full-ID parts report the expected model, geometry, OOB size, and ECC requirement.
- Regression tests should include chips sharing the same device ID to confirm full-ID ordering remains effective.
- Adding a table entry should be paired with hardware datasheet validation and BBT/ECC scan checks on the target part.
