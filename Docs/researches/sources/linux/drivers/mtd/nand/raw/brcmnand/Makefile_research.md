# Research: sources/linux/drivers/mtd/nand/raw/brcmnand/Makefile

## Purpose
This Makefile connects Broadcom NAND Kconfig symbols to the core and glue driver objects.

## Important APIs and Data Structures
The key Kbuild assignments map each symbol to an object: `iproc_nand.o`, `bcmbca_nand.o`, `bcm6368_nand.o`, `brcmstb_nand.o`, `brcmnand.o`, and `bcma_nand.o`.

## Control Flow
Kbuild includes each object when its config symbol is built-in or modular. The comment states that link order matters and places more specific glue objects, such as `iproc_nand.o`, before generic `brcmstb_nand.o`.

## Dependencies
This file depends on the symbols declared in `Kconfig`. The glue objects depend on exported symbols from `brcmnand.o`, while `brcmnand.o` provides the shared implementation.

## Integration Points
It is the build-time integration point for all files in the listed `brcmnand` subset. Platform-specific files register their own platform drivers, and the core object exports the probe/remove/PM helpers they call.

## Risks
Changing order can alter which driver binds first for overlapping compatible strings. Omitting `brcmnand.o` while enabling glue would create unresolved references to `brcmnand_probe`, `brcmnand_remove`, or `brcmnand_pm_ops`.

## Test and Build Signals
A successful build with `CONFIG_MTD_NAND_BRCMNAND` produces the core object. Enabling each glue option should produce the matching object and link without unresolved exported symbols. Multi-glue builds should preserve the intended ordering.
