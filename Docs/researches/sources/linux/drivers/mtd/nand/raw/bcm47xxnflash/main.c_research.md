# Research: sources/linux/drivers/mtd/nand/raw/bcm47xxnflash/main.c

## Purpose
This file is the platform-driver front end for the BCM47XX NAND flash driver on BCMA buses. It allocates private state, selects a chip-specific operation implementation, registers the MTD device with BCM47XX partition parsing, and handles removal.

## Important APIs and Data Structures
The driver uses `struct bcm47xxnflash` from the local header and platform data `struct bcma_nflash`. It embeds a `nand_chip`, converts it to `mtd_info`, and uses `nand_set_controller_data()` to make private state available to operation callbacks. The partition parser list is `{"bcm47xxpart", NULL}`.

## Control Flow
`bcm47xxnflash_probe()` obtains `bcma_nflash` platform data, allocates `bcm47xxnflash`, sets MTD parent, derives the ChipCommon pointer with `container_of(nflash, struct bcma_drv_cc, nflash)`, and dispatches to `bcm47xxnflash_ops_bcm4706_init()` only for `BCMA_CHIP_ID_BCM4706`. After the hardware-specific init scans the NAND, probe stores drvdata and registers the MTD device through `mtd_device_parse_register()`.

`bcm47xxnflash_remove()` unregisters the MTD device and calls `nand_cleanup()`.

## Dependencies
The file depends on Linux module/platform APIs, BCMA headers, raw NAND/MTD APIs through the local header, and the BCM4706 ops implementation.

## Integration Points
The platform driver name is `bcma_nflash`, so it binds to BCMA-provided NAND flash platform devices. Partition integration uses the `bcm47xxpart` parser. Hardware support is delegated entirely to `ops_bcm4706.c`.

## Risks
Unsupported BCMA chip IDs fail probe with `-ENOTSUPP`, so BCM47XX-like devices not matching BCM4706 require another ops implementation. `mtd_device_parse_register()` runs after `nand_scan()` inside the ops init, so partial init failures must be cleaned by the caller or ops path. Probe assumes valid platform data.

## Test and Build Signals
Expected runtime logs include unsupported-device errors for non-BCM4706 chips, initialization failure logs from the ops file, and MTD registration failure logs. Successful operation requires `nand_scan()` in `ops_bcm4706.c` and partition parser registration through `bcm47xxpart`.
