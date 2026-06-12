# Research: sources/linux/drivers/mtd/nand/raw/ingenic/ingenic_nand_drv.c

## Purpose
This file implements the Ingenic JZ47xx NAND controller driver for NAND attached through the JZ4780 NEMC-style external memory controller. It supports multiple chip-select banks, integrates optional Ingenic hardware ECC engines, registers MTD devices for child NAND nodes, and implements the modern raw NAND `exec_op` interface.

## Important APIs/Data Structures
`struct jz_soc_info` describes SoC-specific data, address, command offsets, OOB layout, and whether OOB must be read first. `struct ingenic_nfc` owns the controller, ECC handle, NEMC bank mappings, chip list, and flexible `cs[]` array. `struct ingenic_nand` embeds `nand_chip` and stores optional busy/WP GPIOs plus a `reading` bit used by ECC callbacks.

Important callbacks are `ingenic_nand_attach_chip()`, `ingenic_nand_exec_op()`, `ingenic_nand_ecc_hwctl()`, `ingenic_nand_ecc_calculate()`, and `ingenic_nand_ecc_correct()`. OOB layouts are provided for the Qi LB60 board and JZ4725B.

## Control Flow
Probe obtains the number of NEMC banks, allocates controller state, loads SoC match data, gets an ECC engine with `of_ingenic_ecc_get()`, initializes the NAND controller, and iterates child nodes. Each child is mapped to a NEMC bank from its `reg` property, set to NAND type, ioremapped, assigned GPIOs, scanned with one target, registered as an MTD device, and added to the cleanup list.

`exec_op` asserts the NEMC bank, walks NAND operation instructions, emits command/address bytes to SoC-specific offsets, copies data through 8-bit or 16-bit I/O accessors, waits for ready through GPIO or software polling, applies instruction delays, and deasserts the bank. Attach computes ECC bytes, installs hardware ECC callbacks when `NAND_ECC_ENGINE_TYPE_ON_HOST` is selected, validates OOB space, adjusts flash-BBT options, and selects the correct OOB layout.

## Dependencies
The driver depends on raw NAND, MTD registration, OF child nodes, GPIO descriptors, JZ4780 NEMC helper APIs, and the local Ingenic ECC interface. It also uses board compatibility checks for the legacy Qi LB60 OOB layout.

## Integration Points
Device tree child nodes represent NAND chips or chip selects. The parent node can point to an ECC engine through the phandle consumed by `of_ingenic_ecc_get()`. Per-SoC compatibles select `jz4740_soc_info`, `jz4725b_soc_info`, or `jz4780_soc_info`. The NAND core invokes controller `exec_op` and `attach_chip`; the ECC core invokes the installed calculate/correct callbacks.

## Risks
The controller defaults every chip to `NAND_ECC_ENGINE_TYPE_ON_HOST`, so probe requires a usable ECC engine unless the NAND core or DT overrides the ECC mode before attach. `of_ingenic_ecc_get()` returning `NULL` for no phandle is not an error here, but attach rejects hardware ECC if `nfc->ecc` is missing. The 16-bit data path passes `instr->ctx.data.len` directly to `ioread16_rep()` and `iowrite16_rep()`, so length interpretation must match the kernel helper contract. OOB layout decisions preserve legacy behavior and may be difficult to change without breaking existing flash images.

## Test/Build Signals
Build with each compatible SoC data path and with all ECC engines. Runtime signals include successful NEMC bank count detection, child-node scan, ECC phandle resolution or clean probe deferral, MTD registration per child, read/write operation success through `exec_op`, and ECC correction results from the selected hardware engine.
