# Research: sources/linux/drivers/spi/spi-dw-mmio.c

## Purpose
`spi-dw-mmio.c` is the platform/MMIO glue driver for the shared DesignWare SPI core. It maps registers, obtains clocks, reset controls, IRQs, device properties, and SoC-specific chip-select quirks, then registers the common `dw_spi` controller through `dw_spi_add_controller()`.

## Important APIs/Data Structures
`struct dw_spi_mmio` wraps the core `struct dw_spi` with functional clocks, optional peripheral clock, reset control, and a private SoC pointer. `struct dw_spi_mscc` stores Microchip/Microsemi syscon and SPI master override registers. The driver-specific init functions include MSCC Ocelot/Jaguar2/Sparx5 setup, Amazon Alpine capability setup, PSSI/HSSI DMA setup, Intel HSSI setup, Mount Evans and K210 FIFO erratum handling, and AMD Pensando Elba chip-select override setup.

## Control Flow
Probe allocates `dw_spi_mmio`, maps resource 0, stores the physical base, obtains IRQ 0, enables the main clock and optional `pclk`, deasserts optional reset, reads `reg-io-width` and `num-cs`, runs the matched init callback, enables runtime PM, and calls `dw_spi_add_controller()`. Removal unregisters the shared controller, disables runtime PM, and asserts reset. Suspend calls `dw_spi_suspend_controller()`, asserts reset, and disables clocks; resume enables clocks, deasserts reset, and calls `dw_spi_resume_controller()`.

## Dependencies
The file depends on platform devices, OF/ACPI/property matching, clocks, resets, regmap/syscon, runtime PM, and the shared `spi-dw.h` API. Several paths depend on external syscon compatibles and on `CONFIG_SPI_MUX` for Sparx5.

## Integration Points
The OF match table is the main integration surface. Compatible strings select either generic DW PSSI/HSSI setup or SoC quirks. The driver exports no symbols; it imports the `"SPI_DW_CORE"` namespace from the common DW SPI implementation. SoC chip-select override functions call `dw_spi_set_cs()` after manipulating external registers so the common core still drives the serial engine state.

## Risks
Chip-select handling is highly SoC-specific. MSCC and Elba code override CS outside the DW SER register and must preserve the core's expectation that a native CS bit starts the engine. FIFO length overrides for Mount Evans and K210 are erratum workarounds; removing them may reintroduce corruption or RX overflow. Resume paths assume clocks and reset calls succeed but do not check all return values. Missing syscon nodes or absent `CONFIG_SPI_MUX` intentionally fail probe for affected devices.

## Test/Build Signals
Build coverage needs `CONFIG_SPI_DW_MMIO` and dependencies for OF, ACPI, clk, reset, regmap, and syscon. Runtime validation includes probe success for generic `snps,dw-apb-ssi`, DMA channel discovery for PSSI/HSSI variants, suspend/resume cycles, and chip-select waveform checks on MSCC, Sparx5, and Elba platforms. Error messages about missing syscon, reset deassertion, or `CONFIG_SPI_MUX` identify integration failures.
