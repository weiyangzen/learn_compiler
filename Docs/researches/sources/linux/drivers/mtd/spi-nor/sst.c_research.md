# Research: sources/linux/drivers/mtd/spi-nor/sst.c

## Purpose
This file registers SST/Microchip SPI NOR parts and handles SST-specific behavior: limited SST26VF software protection support and Auto Address Increment word programming for older SST devices.

## Important APIs/data structures
The manufacturer object is `spi_nor_sst`. `sst_nor_parts` lists `struct flash_info` entries with SST IDs, lock flags, volatile SWP flags, and `SST_WRITE` manufacturer flags. `sst26vf_nor_locking_ops` implements only whole-chip unlock through `spi_nor_global_block_unlock()`. `sst_nor_write()` replaces the MTD `_write` method for `SST_WRITE` parts.

## Control flow
At late init, SST26VF fixups install custom locking ops. The global SST late init checks `nor->info->mfr_flags` and assigns `nor->mtd._write = sst_nor_write` for AAI-programming parts. The custom write path prepares and locks the SPI NOR device, starts with a byte program for odd addresses, writes aligned two-byte AAI chunks, disables writes to terminate AAI, then writes any trailing byte.

## Dependencies
The file depends on SPI NOR core helpers for write enable/disable, data programming, readiness waits, controller locking, config-register reads, and global block unlock. It uses `mtd_to_spi_nor()` to bridge MTD writes to the SPI NOR instance.

## Integration points
Part matching feeds capabilities into the generic SPI NOR probe path. The custom `_write` MTD hook is visible to all MTD users writing these SST chips. Locking ops are consumed by `swp.c` wrappers once SPI NOR installs MTD lock/unlock methods.

## Risks
The AAI write sequence is stateful; failing to write-disable after word programming can leave the chip in a surprising program state. Partial write accounting uses `*retlen += actual`, so callers depend on correct `actual` updates on early failures. SST26VF lock support intentionally rejects partial lock/unlock and lock-status queries, which can surprise generic users.

## Test/build signals
Build success requires SPI NOR core symbols and SST entries. Runtime checks include successful writes at odd/even offsets, correct `retlen`, readiness after AAI, and full-device unlock returning success only when BPNV indicates no permanent locks. Unsupported lock operations should return `-EOPNOTSUPP` or `-EINVAL` for partial unlock.
