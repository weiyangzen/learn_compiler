# Research: sources/linux/drivers/mtd/spi-nor/swp.c

## Purpose
This file implements default SPI NOR software write-protection using status-register block-protect bits. It translates MTD lock/unlock/is_locked requests into BP/TB/SRWD status-register updates.

## Important APIs/data structures
The central operations are `spi_nor_sr_lock()`, `spi_nor_sr_unlock()`, and `spi_nor_sr_is_locked()`, grouped in `spi_nor_sr_locking_ops`. Public setup helpers are `spi_nor_init_default_locking_ops()`, `spi_nor_try_unlock_all()`, and `spi_nor_set_mtd_locking_ops()`. Internal helpers compute BP masks, TB masks, minimum protected length, and protected address ranges from `nor->flags` and `nor->params->size`.

## Control flow
Initialization installs default locking ops into `nor->params`, then `spi_nor_set_mtd_locking_ops()` exposes MTD `_lock`, `_unlock`, and `_is_locked`. Each MTD entry point prepares and locks the NOR device, calls the selected locking op, and unprepares. The lock/unlock algorithms read SR, determine whether top or bottom protection can satisfy the request without changing unrelated regions, compute the new BP/TB/SRWD bits, and write back through `spi_nor_write_sr_and_check()`.

## Dependencies
This code depends on SPI NOR flags such as `SNOR_F_HAS_LOCK`, `SNOR_F_HAS_SR_TB`, `SNOR_F_HAS_4BIT_BP`, and `SNOR_F_NO_WP`, plus status register bit definitions from the core. It uses MTD callbacks, `spi_nor_read_sr()`, and generic prep/unprep locking.

## Integration points
Manufacturer tables and SFDP parsing set flags that shape the BP/TB interpretation. MTD users call the installed lock operations. Probe-time unlock behavior calls `spi_nor_try_unlock_all()` for backward compatibility on chips that power up protected.

## Risks
Only non-complemented block-protect layouts are supported; SEC/CMP-style variants are not modeled here. The algorithms deliberately reject requests that would unlock or lock unrelated areas, so some valid hardware states may be unreachable through arbitrary ranges. Mis-set flags for BP3 or TB bit location directly corrupt range calculations.

## Test/build signals
Build coverage comes from SPI NOR core compilation. Runtime validation should exercise full unlock, top-region lock, bottom-region lock, status readback, and no-op cases. Expected failures are `-EINVAL` for unsupported ranges and ignored debug-only errors from best-effort power-on unlock.
