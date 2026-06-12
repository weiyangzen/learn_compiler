# Research: sources/linux/drivers/spi/spi-fsl-lib.h

## Purpose
`spi-fsl-lib.h` defines the shared private data and helper declarations for Freescale SPI/eSPI controller drivers. It is the contract between the main MPC8xxx SPI driver, CPM/QE support, and the small shared library implementation.

## Important APIs/Data Structures
`struct mpc8xxx_spi` is the central legacy Freescale SPI state object. It stores device and register base, current TX/RX pointers, CPM/QE parameter RAM and buffer descriptors, active transfer and DMA mappings, dummy DMA addresses, typed RX/TX callbacks, transfer count, IRQ, timing state, input clock, shift values, mode flags, completion, and optional `CONFIG_SPI_FSL_SPI` fields such as controller type, native chip-select count, max bits per word, and shift callback. `struct spi_mpc8xxx_cs` caches per-device transfer callbacks, shifts, and mode register value. `struct mpc8xxx_spi_probe_info` combines platform data with an optional boot chip-select register pointer.

## Control Flow
The header provides inline big-endian register accessors and declares typed buffer helpers, OF/platform-data helpers, common probe initialization, and mode-string formatting. It does not implement transfer logic directly; consumers fill or read the state fields during setup, transfer, interrupt, and cleanup paths.

## Dependencies
The header includes `asm/io.h` and relies on Freescale platform data types such as `struct fsl_spi_platform_data`, plus CPM structures when `CONFIG_FSL_SOC` is enabled through included users.

## Integration Points
`spi-fsl-lib.c`, `spi-fsl-spi.c`, and `spi-fsl-cpm.c` all include this header. The header's state layout is the primary integration point between CPU-mode and CPM-mode transfers. The register accessors are used by the main driver to program `struct fsl_spi_reg` fields defined in `spi-fsl-spi.h`.

## Risks
Many fields have mode-specific meaning. For example, CPM DMA fields are irrelevant in CPU mode, and shift callbacks are only compiled with `CONFIG_SPI_FSL_SPI`. Incorrect flags can make the main driver call CPM stubs or use wrong byte shifts. The inline accessors are big-endian only, matching the legacy hardware but not interchangeable with little-endian register blocks.

## Test/Build Signals
Build coverage should include combinations of `CONFIG_SPI_FSL_SPI`, `CONFIG_FSL_SOC`, and CPM/QE support. Runtime validation is through the dependent drivers: correct mode logging, correct byte order for all word sizes, and successful CPU and CPM transfer completion.
