# Research: sources/linux/drivers/mtd/spi-nor/atmel.c

## Purpose
`atmel.c` defines Atmel/Adesto SPI NOR flash part metadata and device-specific software write-protection fixups for the SPI NOR core.

## Important APIs/Data Structures
- `atmel_nor_parts[]` is the manufacturer flash table of `struct flash_info` entries.
- `at25fs_nor_locking_ops` supports legacy full-chip unlock for AT25FS parts that do not have normal block-protection support.
- `atmel_nor_global_protection_ops` implements full-chip global protect/unprotect and status checking for parts with volatile global protection.
- `spi_nor_atmel` exposes the manufacturer name, table, and count to the SPI NOR core.

## Control Flow
For AT25FS010/AT25FS040, late init installs locking operations where lock and is_locked are unsupported but full-chip unlock clears the status register. For global-protection parts, lock/unlock first require the operation to cover the full flash size, read the status register, clear `SR_SRWD` if necessary, set or clear the Atmel global protection mask, and write the status register. The table assigns fixups and capabilities per JEDEC ID.

## Dependencies
The file depends on SPI NOR core definitions from `core.h`, public SPI NOR APIs, status-register helpers, flash-info macros such as `SNOR_ID`, and size constants.

## Integration Points
The manufacturer descriptor is linked into the composite SPI NOR core via `spi-nor/Makefile`. SPI NOR scan uses the table to identify parts, apply no-SFDP capabilities, set software protection flags, and install late fixups.

## Risks
Global protect/unprotect only supports whole-chip ranges; partial lock requests return `-EINVAL`. `atmel_nor_is_global_protected()` returns true if all BP bits are set, not whether a specific range is protected. The global protection write deliberately avoids `spi_nor_write_sr_and_check()`, so behavior depends on Atmel pseudo-command semantics. Incorrect flags in `atmel_nor_parts[]` can change erase sizes, read modes, or write-protection policy.

## Test/Build Signals
Tests should cover JEDEC ID matching, full-chip unlock for AT25FS devices, global protect/unprotect with SRWD set and clear, invalid partial ranges, volatile SWP boot policies, and SFDP/no-SFDP fallback capabilities. Build signals include successful linkage of `spi_nor_atmel` into `spi-nor.o`.
