# Research: sources/linux/drivers/spi/spi-loongson.h

## Purpose
`spi-loongson.h` is the private interface shared by Loongson SPI core, PCI wrapper, and platform wrapper. It defines register offsets, key register bits, the shared state structure, and exported function declarations.

## Important APIs/data structures
- Register offsets include `LOONGSON_SPI_SPCR_REG`, `SPSR`, `FIFO`, `SPER`, `PARA`, `SFCS`, and `TIMI`.
- Register bits include `LOONGSON_SPI_PARA_MEM_EN`, CPHA/CPOL/SPE bits, RX FIFO empty, write collision, and transfer complete flags.
- `struct loongson_spi` carries the common controller state and cached register values used by suspend/resume.
- Declarations expose `loongson_spi_init_controller()` and `loongson_spi_dev_pm_ops`.

## Control flow
This header has no executable flow. It enables the wrappers to pass a mapped register base into the core and lets both wrappers attach the same PM ops. The core uses the offsets and bit definitions to initialize, transfer, and save/restore hardware state.

## Dependencies
It includes Linux bit, PM, and type definitions, and forward-declares `struct device` and `struct spi_controller`. Its build participation is indirect through `spi-loongson-core.c`, `spi-loongson-pci.c`, and `spi-loongson-plat.c`.

## Integration points
The header is the internal boundary between bus-specific discovery code and shared controller implementation. It must stay synchronized with the register programming in `spi-loongson-core.c`.

## Risks
Incorrect offset or bit definitions affect all Loongson front-ends. The struct contains cached one-byte register values and `u64 clk_rate`; layout changes must remain compatible with core suspend/resume and transfer code.

## Test/build signals
Header correctness is signaled by successful compilation of all three Loongson files. Runtime validation comes indirectly from PCI/platform probe, transfers, chip-select control, and PM resume restoring the cached register set.
