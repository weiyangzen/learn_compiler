# Research: sources/linux/drivers/mtd/nand/raw/orion_nand.c

## Purpose

`orion_nand.c` is a small raw NAND glue driver for Marvell Orion SoC platforms. It maps a platform memory resource as the NAND data window, translates NAND CLE/ALE control into address offsets based on board data or device-tree properties, chooses a default software Hamming ECC policy, scans one chip, and registers the MTD device.

## Important APIs/Data Structures

- `struct orion_nand_info` embeds `struct nand_controller`, one `struct nand_chip`, and an optional clock handle.
- `struct orion_nand_data` comes from platform data and supplies `cle`, `ale`, `width`, `chip_delay`, and optional partitions.
- `orion_nand_cmd_ctrl()` emits command/address bytes to offset `1 << cle` or `1 << ale`, with an extra shift for 16-bit bus mode.
- `orion_nand_read_buf()` performs optimized reads, using ARM `ldrd` on ARMv5+ or `readsl()` elsewhere, then trailing byte reads.
- `orion_nand_attach_chip()` defaults soft ECC with unknown algorithm to Hamming.

## Control Flow

Probe allocates controller/chip state, initializes the raw NAND controller, maps the IO resource, obtains board data from OF or platform data, assigns legacy callbacks, enables an optional clock, sets default soft ECC, scans one NAND target, and registers `mtd->name = "orion_nand"` with static platform partitions. Remove unregisters the MTD device and calls `nand_cleanup()`.

## Dependencies

The driver depends on `linux/mtd/rawnand.h` legacy NAND callbacks, platform devices, optional clocks, OF properties (`cle`, `ale`, `bank-width`, `chip-delay`), and legacy platform data from `linux/platform_data/mtd-orion_nand.h`.

## Integration Points

- Device-tree compatible: `marvell,orion-nand`.
- Legacy platform-device alias: `platform:orion_nand`.
- MTD partition integration uses `mtd_device_register()` with `board->parts` and `board->nr_parts`.
- The NAND core calls the driver's legacy `cmd_ctrl` and `read_buf` callbacks during scan and IO.

## Risks

- If OF probing fails to allocate or populate `board`, later unconditional accesses to `board` assume valid data.
- Only one NAND chip is scanned.
- `WARN(board->width > 16)` does not reject invalid bus widths; invalid values still fall through as 8-bit.
- Command/address offset calculation depends on correct `cle`/`ale` bit numbers and bus-width handling.
- The optimized ARM read path is architecture-specific and sensitive to alignment.

## Test/Build Signals

- Build requires platform NAND, raw NAND, and Orion platform data support.
- Probe should show a registered `orion_nand` MTD, optional clock enable success, and successful `nand_scan()`.
- Runtime checks should cover 8-bit and 16-bit bus widths, DT defaults for missing `cle`/`ale`, partition registration, and read-buffer alignment cases.
