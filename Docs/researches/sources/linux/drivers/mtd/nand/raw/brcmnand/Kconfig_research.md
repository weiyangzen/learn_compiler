# Research: sources/linux/drivers/mtd/nand/raw/brcmnand/Kconfig

## Purpose
This Kconfig file defines configuration symbols for the Broadcom NAND controller core and its platform glue drivers. The controller originated on STB chips but is reused across BCM7xxx, BCM3xxx, BCM63xxx, iProc/Cygnus, BCMBCA, and BCMA-attached SoCs.

## Important APIs and Data Structures
There are no runtime APIs. Important symbols are `MTD_NAND_BRCMNAND` for the core and `MTD_NAND_BRCMNAND_BCM63XX`, `MTD_NAND_BRCMNAND_BCMA`, `MTD_NAND_BRCMNAND_BCMBCA`, `MTD_NAND_BRCMNAND_BRCMSTB`, and `MTD_NAND_BRCMNAND_IPROC` for glue layers.

## Control Flow
The glue symbols are only visible inside `if MTD_NAND_BRCMNAND`, so the common core must be enabled before platform adapters are selected. Defaults tie several glue drivers to architecture symbols such as `BCM63XX`, `ARCH_BCMBCA`, `ARCH_BRCMSTB`, and `ARCH_BCM_IPROC`.

## Dependencies
The core depends on `ARM || ARM64 || MIPS || COMPILE_TEST` and `HAS_IOMEM`. BCMA glue additionally depends on `BCMA_NFLASH` and `BCMA`.

## Integration Points
These symbols control which objects the `brcmnand/Makefile` builds. Glue drivers call exported `brcmnand_probe()`, `brcmnand_remove()`, and use `brcmnand_pm_ops` from the core.

## Risks
Selecting a glue driver without its bus/platform support is guarded for BCMA but mostly handled by architecture defaults for other platforms. Link order matters in the Makefile, so enabling multiple glue drivers can affect platform-driver match precedence even though Kconfig only expresses symbol availability.

## Test and Build Signals
Expected build signals are that enabling the core builds `brcmnand.o`, and enabling glue symbols adds their corresponding objects. `COMPILE_TEST` should allow non-target architecture compile coverage as long as I/O dependencies are available.
