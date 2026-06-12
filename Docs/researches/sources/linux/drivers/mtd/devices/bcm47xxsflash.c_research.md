# Research: sources/linux/drivers/mtd/devices/bcm47xxsflash.c

## Purpose
This file implements an MTD NOR driver for serial flash attached through Broadcom BCMA ChipCommon hardware on BCM47xx-style systems. It supports ST-style and Atmel-style serial flash operations through BCMA flash control registers.

## Important APIs and Data Structures
- Driver private state: `struct bcm47xxsflash` from `bcm47xxsflash.h`.
- MTD callbacks: `bcm47xxsflash_erase`, `bcm47xxsflash_read`, and `bcm47xxsflash_write`.
- Flash helpers: `bcm47xxsflash_cmd`, `bcm47xxsflash_poll`, `bcm47xxsflash_write_st`, and `bcm47xxsflash_write_at`.
- Platform driver: `bcma_sflash_driver` with `.name = "bcma_sflash"`.
- Partition probe list: `"bcm47xxpart"`.

## Control Flow
Probe obtains BCMA serial flash platform data, requests and maps the flash memory resource, selects cached or uncached mapping based on ChipCommon revision, derives flash type from BCMA capabilities, fills MTD geometry from `struct bcma_sflash`, registers the MTD with partition parsing, and polls readiness.

Reads first copy from the fast memory window up to `BCM47XXSFLASH_WINDOW_SZ`, then use indirect reads through flash address/data/control registers beyond that window. Erase issues type-specific commands: ST write-enable plus sector or subsector erase, or Atmel page erase. Writes loop until all data is consumed; ST writes program bytes/page fragments using ChipCommon CSA support on newer cores, while Atmel writes through buffer load/modify/program commands.

## Dependencies
The driver depends on BCMA ChipCommon register APIs, platform device resources, MTD core registration, and opcodes/status bits from `bcm47xxsflash.h`.

## Integration Points
BCMA registers serial flash as a platform device named `"bcma_sflash"`. This driver creates an `mtd_info` named `"bcm47xxsflash"` and lets the BCM47xx partition parser split it. Remove unregisters the MTD and unmaps the window.

## Risks
Hardware timing and register command behavior vary by ChipCommon revision. ST write behavior differs before and after core revision 20. The read callback returns `orig_len` instead of zero on success, which is unusual for MTD callbacks and should be checked against callers. Address-range checks are present for read but write and erase rely more on MTD core validation.

## Test and Build Signals
Build requires `CONFIG_MTD_BCM47XXSFLASH` with `BCMA_SFLASH` and MIPS or ARM. Runtime signals include platform probe, successful partition parsing, correct cached/uncached mapping on relevant SoCs, erase and write across page boundaries, and no timeout messages from command or poll helpers.
