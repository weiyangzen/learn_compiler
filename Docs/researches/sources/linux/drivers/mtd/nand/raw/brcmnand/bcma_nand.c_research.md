# Research: sources/linux/drivers/mtd/nand/raw/brcmnand/bcma_nand.c

## Purpose
This file adapts the shared Broadcom NAND controller core to BCMA ChipCommon NAND blocks. Instead of regular MMIO registers, it supplies custom register read/write callbacks that access NAND registers through BCMA ChipCommon offsets.

## Important APIs and Data Structures
`struct brcmnand_bcma_soc` embeds `struct brcmnand_soc` and stores `struct bcma_drv_cc *cc`. `struct brcmnand_io_ops brcmnand_bcma_io_ops` provides `read_reg` and `write_reg`. `brcmnand_bcma_needs_swapping()` identifies registers whose byte order must be swapped.

The glue also implements `brcmnand_bcma_prepare_data_bus()`, which resets `BCMA_CC_NAND_CACHE_ADDR` before flash-cache access.

## Control Flow
Probe obtains `struct bcma_nflash` platform data, allocates private state, derives the ChipCommon pointer, sets `prepare_data_bus` and custom I/O ops, rejects BCM4706 with a message directing users to `bcm47xxnflash`, then calls `brcmnand_probe()`.

Read/write callbacks translate the core's register offset to a BCMA NAND offset by adding `BCMA_CC_NAND_REVISION`, except for `BRCMNAND_NON_MMIO_FC_ADDR`, which maps to `BCMA_CC_NAND_CACHE_DATA`. Selected spare/device-ID registers are endian-swapped.

## Dependencies
The file depends on BCMA headers, platform-device APIs, raw Broadcom NAND core exports, and `brcmnand.h`.

## Integration Points
It registers platform driver `bcma_brcmnand`. The core detects custom I/O ops via `brcmnand_soc_has_ops()` and uses a static key to route register and flash-cache access through these callbacks.

## Risks
The non-MMIO flash-cache sentinel must not collide with real offsets. Endianness swapping is register-specific and incorrect coverage will corrupt ID/OOB data. BCM4706 is intentionally excluded because it requires the separate `bcm47xxnflash` driver.

## Test and Build Signals
Build requires `CONFIG_MTD_NAND_BRCMNAND_BCMA`, `BCMA`, and `BCMA_NFLASH`. Runtime signals include rejection on BCM4706, successful BCMA platform data lookup, core revision reads through custom ops, correct READID/OOB byte order, and valid flash-cache reads after cache-address reset.
