# Research: sources/linux/drivers/mtd/nand/raw/ingenic/Makefile

## Purpose
This Makefile maps Ingenic NAND Kconfig symbols to build artifacts. It builds the main NAND controller object, conditionally adds common ECC helper code to that object, and builds standalone per-SoC ECC/BCH platform-driver modules.

## Important APIs/Data Structures
The main artifact is `ingenic_nand.o`, enabled by `CONFIG_MTD_NAND_JZ4780`. Its base object list includes `ingenic_nand_drv.o`; when `CONFIG_MTD_NAND_INGENIC_ECC` is enabled, `ingenic_ecc.o` is linked into the same composite object. The hardware ECC engine objects are `jz4740_ecc.o`, `jz4725b_bch.o`, and `jz4780_bch.o`.

## Control Flow
Kbuild first adds `ingenic_nand.o` when the main controller symbol is selected. The `ingenic_nand-y` line always includes the controller driver implementation. The `ingenic_nand-$(CONFIG_MTD_NAND_INGENIC_ECC)` line conditionally links the shared ECC management layer. The three final `obj-*` lines create separate platform drivers for each ECC controller symbol.

## Dependencies
This file depends on the symbols defined in the local Kconfig. The relationship between `ingenic_nand_drv.c` and `ingenic_ecc.c` is compile-time optional through `CONFIG_MTD_NAND_INGENIC_ECC`; the header provides stubs when the common ECC layer is disabled.

## Integration Points
The Makefile is the build integration point between Kconfig and the source files in this directory. It ensures the NAND controller can call common ECC APIs when the selected ECC engine requires them, while keeping the hardware engines as separately probed platform drivers.

## Risks
Because `ingenic_ecc.o` is linked into `ingenic_nand.o` rather than each ECC engine object, build symbol visibility depends on the main NAND object being enabled alongside the ECC engines. The Kconfig nesting currently enforces that relationship, so changes to Kconfig must preserve it or update this Makefile.

## Test/Build Signals
Expected build signals are that `CONFIG_MTD_NAND_JZ4780=m` produces `ingenic_nand.ko`, and selecting each ECC symbol produces its own module object. When any hardware ECC option is enabled, `ingenic_nand.o` should include `ingenic_ecc.o`.
