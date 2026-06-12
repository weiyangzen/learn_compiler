# Research: sources/linux/drivers/mtd/nand/raw/bcm47xxnflash/Makefile

## Purpose
This Makefile builds the BCM47XX NAND flash driver object. It combines the common platform-driver file with BCM4706-specific operations and links the resulting module when `CONFIG_MTD_NAND_BCM47XXNFLASH` is enabled.

## Important APIs and Data Structures
There are no C APIs here. The important build variables are `bcm47xxnflash-y`, which lists `main.o` and `ops_bcm4706.o`, and `obj-$(CONFIG_MTD_NAND_BCM47XXNFLASH)`, which emits `bcm47xxnflash.o` conditionally.

## Control Flow
Kbuild first aggregates `main.o` and `ops_bcm4706.o` into the composite object `bcm47xxnflash.o`. The composite is then included in the build only when the config symbol expands to built-in or module.

## Dependencies
The file depends on Kbuild conventions and the Kconfig symbol defined outside this listed file set. The compiled C files depend on BCMA and raw NAND support.

## Integration Points
It is the build integration point for `main.c` and `ops_bcm4706.c`. `main.c` owns platform-driver registration, while `ops_bcm4706.c` supplies the only supported hardware implementation in this directory.

## Risks
Adding another SoC operation file would require updating `bcm47xxnflash-y`; otherwise the common probe path could reference missing init code or fail to support new chips. Link order is simple here and has no explicit constraints, but unresolved symbols would appear if one listed object were omitted.

## Test and Build Signals
Expected build output is a `bcm47xxnflash.o` object or module containing both source files when `CONFIG_MTD_NAND_BCM47XXNFLASH=y/m`. A missing `bcm47xxnflash_ops_bcm4706_init` symbol indicates this Makefile is not including `ops_bcm4706.o`.
