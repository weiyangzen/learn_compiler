# Research: sources/linux/drivers/spi/spi-fsl-lib.c

## Purpose
`spi-fsl-lib.c` is the small shared library for legacy Freescale SPI/eSPI-family drivers, primarily the MPC8xxx SPI driver and its CPM/QE extension. It provides typed buffer accessors, platform-data extraction from device tree, shared controller initialization, and mode-name reporting.

## Important APIs/Data Structures
The file exports typed RX and TX helpers for `u8`, `u16`, and `u32` buffers. Each helper advances `mpc8xxx_spi->rx` or `mpc8xxx_spi->tx` and applies `rx_shift` or `tx_shift`. `to_of_pinfo()` converts embedded `struct fsl_spi_platform_data` back to `struct mpc8xxx_spi_probe_info`. `mpc8xxx_spi_probe()` initializes shared controller fields. `of_mpc8xxx_spi_probe()` allocates and fills platform data from OF properties.

## Control Flow
The accessor macros expand into six exported functions. RX helpers store shifted register data into the current RX buffer; TX helpers return zero for absent TX buffers or return shifted data from the current TX buffer. Shared probe setup sets supported mode bits, stores the device, default accessors, flags, clock frequency, IRQ, bus number, chip-select count, initial shifts, and completion object. OF probing allocates `mpc8xxx_spi_probe_info`, sets dynamic bus numbering, determines input clock from BRG/sys clock or `clock-frequency`, and translates the `mode` property or compatible string into CPU, CPM1, CPM2, QE, or QE CPU mode flags.

## Dependencies
The file depends on DMA mapping headers, Freescale platform data definitions, OF, platform devices, SPI core, and optionally `sysdev/fsl_soc.h` under `CONFIG_FSL_SOC`.

## Integration Points
`spi-fsl-spi.c` calls `of_mpc8xxx_spi_probe()` before full probe and `mpc8xxx_spi_probe()` inside common host allocation. CPM support and CPU-mode transfer logic both use the exported typed accessors. The platform-data structure created here becomes `dev->platform_data` for the main driver.

## Risks
The library writes `dev->platform_data` from OF probe, so later code assumes that allocation succeeded and persists for the device lifetime. Clock discovery differs sharply between Freescale SoC and non-SoC builds. Mode strings are simple exact comparisons; unexpected values silently leave CPU mode unless compatible strings imply CPM mode.

## Test/Build Signals
Build should cover modular linking because symbols are exported. Runtime signals are indirect through `fsl_spi` probe logs showing CPU/QE/CPM mode. Tests should verify buffer helpers for 8/16/32-bit words and shift settings, OF clock fallback behavior, and mode flag selection for `cpu-qe`, `qe`, `fsl,cpm1-spi`, and `fsl,cpm2-spi`.
