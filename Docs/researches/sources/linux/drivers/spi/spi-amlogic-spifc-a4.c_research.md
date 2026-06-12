# Research: sources/linux/drivers/spi/spi-amlogic-spifc-a4.c

## Purpose
This driver implements the Amlogic A4 SPI flash controller as a `spi-mem` host with optional NAND hardware ECC support. It can handle raw SPI memory transfers and optimized SPI-NAND page operations using data and info buffers.

## Important APIs/Data Structures
- `struct aml_sfc` stores controller resources, regmap, clocks, DMA-safe buffers, ECC context, capabilities, and current SPI settings.
- `struct aml_sfc_caps` and `struct aml_sfc_ecc_cfg` describe supported ECC strengths and controller capabilities.
- `aml_sfc_mem_ops` implements `spi_controller_mem_ops`; `aml_sfc_mem_caps` advertises per-operation frequency.
- NAND ECC integration uses `nand_ecc_engine_ops`, MTD OOB layout operations, and controller-managed info bytes.

## Control Flow
Probe allocates a SPI host, maps registers through regmap, initializes clocks, allocates controller buffers, registers an ECC engine, fills SPI controller memory hooks, and registers the controller. `aml_sfc_exec_op()` sends command/address/dummy phases, then chooses raw I/O or hardware-ECC page read/write when the operation matches SPI-NAND page patterns. Raw I/O sets DMA buffer addresses and issues memory-to-NAND or NAND-to-memory commands. ECC paths prepare data/OOB/info buffers, trigger page operations, check ECC status, and update NAND ECC statistics.

## Dependencies
The driver depends on platform/OF, `spi-mem`, `regmap_mmio`, clock APIs, DMA mapping helpers, NAND/MTD ECC abstractions, and SPI-NAND opcode conventions. Kconfig selects `REGMAP_MMIO` and depends on `ARCH_MESON || COMPILE_TEST`.

## Integration Points
The OF match table binds Amlogic A4-compatible hardware with capability data. SPI-NAND integrates through both `spi-mem` operations and NAND ECC engine callbacks. MTD uses the OOB layout operations when hardware ECC is active.

## Risks
ECC page-operation detection is specific to opcode, data size, and layout; mismatches can bypass hardware ECC or use it incorrectly. DMA-safe buffer handling must account for alignment and kernel address safety. Timeout cycle calculation and command completion polling are central to avoiding hangs. OOB/user-byte packing is tightly coupled to the configured ECC step and strength.

## Test/Build Signals
Compile should include SPI memory, regmap, and NAND/MTD ECC headers. Runtime validation should cover raw SPI-NOR-style reads/writes, SPI-NAND reads/writes with hardware ECC, OOB access, uncorrectable ECC reporting, and clock setup at min/max frequencies. Kconfig help notes the driver does not support generic SPI.
