# Research: sources/linux/drivers/mtd/nand/raw/brcmnand/brcmnand.h

## Purpose
This header defines the public interface between the Broadcom NAND core and its SoC glue drivers. It also centralizes endian-aware MMIO helpers and optional SoC hook dispatch.

## Important APIs and Data Structures
`struct brcmnand_soc` is the key glue contract. It can provide controller-ready interrupt ack/enable hooks, data-bus prepare/unprepare hooks, a custom flash-cache read hook, and optional `struct brcmnand_io_ops` for non-MMIO register access. `struct brcmnand_io_ops` contains `read_reg` and `write_reg`.

`BRCMNAND_NON_MMIO_FC_ADDR` is a sentinel offset used by non-MMIO implementations to identify flash-cache access. Public functions are `brcmnand_probe()`, `brcmnand_remove()`, and exported `brcmnand_pm_ops`.

## Control Flow
Glue drivers allocate a SoC-private structure embedding `brcmnand_soc`, fill relevant hooks, then call `brcmnand_probe(pdev, soc)`. The core calls inline helpers `brcmnand_soc_data_bus_prepare()` and `brcmnand_soc_data_bus_unprepare()` around data-bus access. If custom I/O ops are present, the core reads and writes controller registers through `brcmnand_soc_read()` and `brcmnand_soc_write()`.

## Dependencies
The header depends on Linux types and I/O helpers. Big-endian MIPS behavior is handled by `brcmnand_readl()` and `brcmnand_writel()`, which choose raw or relaxed access depending on configuration.

## Integration Points
All listed `brcmnand` glue files include this header. `brcmnand.c` consumes the hooks and exports the functions declared here. The header is therefore the stable local ABI across STB, iProc, BCMBCA, BCM6368, and BCMA adapters.

## Risks
Custom I/O ops must provide both read and write callbacks; partial ops are treated as absent. The flash-cache sentinel must be handled by any non-MMIO adapter that enables ops. Data-bus prepare hooks must be balanced by unprepare calls. Endianness helpers encode architecture assumptions that are important for MIPS big-endian systems.

## Test and Build Signals
Build failures usually indicate prototype mismatches between glue and core. Runtime signals include successful probe through each glue driver, correct controller revision reads using either MMIO or custom ops, and correct behavior of SoC interrupt and data-bus hooks.
