# Research: sources/linux/drivers/mtd/nand/raw/ingenic/Kconfig

## Purpose
This Kconfig fragment defines the build-time configuration surface for Ingenic JZ47xx NAND support. It gates the main JZ4780 NAND controller driver and the selectable ECC/BCH engines used by the Ingenic NAND stack.

## Important APIs/Data Structures
The important symbols are `MTD_NAND_JZ4780`, `MTD_NAND_INGENIC_ECC`, `MTD_NAND_JZ4740_ECC`, `MTD_NAND_JZ4725B_BCH`, and `MTD_NAND_JZ4780_BCH`. `MTD_NAND_INGENIC_ECC` is a hidden boolean selected by each hardware ECC engine and controls whether the common `ingenic_ecc.c` helper layer is compiled into the main NAND object.

## Control Flow
Configuration starts with `MTD_NAND_JZ4780`, a tristate that depends on `MIPS || COMPILE_TEST` and `JZ4780_NEMC`. All subsequent ECC options are nested under `if MTD_NAND_JZ4780`, so they are only visible when the main Ingenic NAND controller is enabled. Selecting a per-SoC ECC option also selects `MTD_NAND_INGENIC_ECC`, enabling common ECC symbols used by the NAND driver.

## Dependencies
The main controller depends on the JZ4780 NEMC support because `ingenic_nand_drv.c` controls external memory banks through NEMC helpers. The ECC options depend indirectly on the main NAND symbol through the surrounding conditional. The help text identifies module names for the three ECC engines.

## Integration Points
This file integrates the Ingenic source directory with kernel configuration. Its symbols are consumed by `ingenic/Makefile`, where they decide whether `ingenic_nand.o`, `ingenic_ecc.o`, and the three ECC/BCH platform drivers are built.

## Risks
The whole ECC menu is hidden unless `MTD_NAND_JZ4780` is enabled, even though the listed ECC engines cover JZ4740, JZ4725B, and JZ4780 SoCs. That is intentional in this file's structure but can surprise users expecting a standalone ECC option. `MTD_NAND_INGENIC_ECC` has no prompt, so it can only be selected by the engine drivers.

## Test/Build Signals
Useful build checks are `MTD_NAND_JZ4780=y/m` with each ECC engine enabled as built-in or module, and a `COMPILE_TEST` build on non-MIPS. The expected Kconfig-to-Makefile signal is that selecting an ECC engine also compiles the common ECC helper code through `CONFIG_MTD_NAND_INGENIC_ECC`.
