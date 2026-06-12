# Research: sources/linux/drivers/mtd/nand/raw/sm_common.c

## Purpose

`sm_common.c` provides shared SmartMedia and xD raw NAND support. It defines media-specific OOB layouts, bad-block marking, legacy ID tables, and a registration helper exported to card-reader or platform drivers.

## Important APIs/Data Structures

- `sm_register_device(struct mtd_info *mtd, int smartmedia)` is the exported entry point. It selects either SmartMedia or xD flash IDs, scans the NAND chip, and registers the resulting MTD device.
- `nand_smartmedia_flash_ids` and `nand_xd_flash_ids` list legacy device IDs, sizes, erase sizes, ROM flags, and `NAND_BROKEN_XD` flags for larger xD cards.
- `oob_sm_ops` handles 512-byte SmartMedia sectors with two 3-byte ECC regions and free/reserved LBA fields.
- `oob_sm_small_ops` handles 256-byte small-page devices with a reduced OOB layout.
- `sm_block_markbad()` writes a `struct sm_oob` with `block_status = 0x0f` using `mtd_write_oob()`.

## Control Flow

The exported registration helper converts `mtd_info` back to `nand_chip`, sets `NAND_SKIP_BBTSCAN`, assigns `sm_controller_ops` to the dummy controller, scans with the selected ID table, and registers the device. If MTD registration fails, it calls `nand_cleanup()`.

During attach, `sm_attach_chip()` sets the SmartMedia bad-block marker position to byte `0x05`, uses seven valid bits, installs the SmartMedia-specific `block_markbad` callback, and chooses the OOB layout based on `mtd->writesize`. Unsupported write sizes fail with `-ENODEV`.

## Dependencies

- Raw NAND scan-with-IDs support.
- MTD OOB layout API and MTD OOB write API.
- `sm_common.h` for `struct sm_oob` constants and helper predicates.
- Kernel size macros for legacy ID table capacities.

## Integration Points

- Other drivers call `sm_register_device()` after setting up the low-level NAND bus access callbacks in their `nand_chip`.
- The helper owns the scan/register/cleanup flow for SmartMedia/xD media, but not the physical controller.
- The dummy controller attach hook lets this helper impose SmartMedia OOB and bad-block conventions without a real controller object.

## Risks

- `NAND_SKIP_BBTSCAN` and custom bad-block marker rules are intentional for SmartMedia/xD but differ from typical raw NAND defaults.
- The small-page OOB layout is explicitly not fully SmartMedia-compliant for 256-byte devices except when higher-level `smftl` bypasses it.
- Bad-block marking assumes calls arrive on erase-block boundaries and writes the full 16-byte SmartMedia OOB structure.
- ID tables are legacy and fixed; unsupported or newer cards will not be recognized through this helper.

## Test/Build Signals

- Build requires raw NAND, MTD, and `sm_common.h`.
- Tests should exercise both SmartMedia and xD ID table selection, 512-byte and 256-byte OOB layout queries, bad-block marking, and registration cleanup on failure.
- Runtime indicators include `sm_common: can't mark sector...` notices and scan failure from unknown IDs.
