# Research: sources/linux/drivers/spi/spi-fsl-cpm.h

## Purpose
`spi-fsl-cpm.h` declares the CPM/QE buffer-descriptor interface used by the Freescale MPC8xxx SPI driver. It isolates CPM-specific support behind a small set of functions and provides no-op stubs when Freescale SoC support is not enabled.

## Important APIs/Data Structures
The header includes `spi-fsl-lib.h` for `struct mpc8xxx_spi` and declares six operations: reinitialize TX/RX state, start CPM buffers for one `spi_transfer`, complete/unmap buffers, handle CPM IRQ events, initialize CPM resources, and free CPM resources. The API is intentionally stateful; all persistent state lives inside `struct mpc8xxx_spi`.

## Control Flow
When `CONFIG_FSL_SOC` is enabled, callers link to the implementations in `spi-fsl-cpm.c`. Otherwise each function becomes an inline no-op or success-returning stub. This lets `spi-fsl-spi.c` compile regardless of SoC support while naturally disabling CPM mode behavior on unsupported builds.

## Dependencies
The header depends on the shared FSL SPI library header and indirectly on Linux SPI transfer types. The real functions depend on CPM/QE platform support, but that dependency is hidden from generic users by the preprocessor guard.

## Integration Points
`spi-fsl-spi.c` includes this header and calls the functions whenever `SPI_CPM_MODE` appears in `mpc8xxx_spi->flags`. `spi-fsl-cpm.c` provides the exported symbols for modular builds. The stubs preserve the same signatures, minimizing conditional code in the main driver.

## Risks
The stub behavior can mask configuration errors: if `SPI_CPM_MODE` is somehow selected without `CONFIG_FSL_SOC`, initialization reports success and transfer hooks do nothing meaningful. Correct platform configuration must prevent that combination. Because this header exposes no ownership details, all DMA and MURAM lifetime correctness depends on the implementation and caller pairing init/free and bufs/complete.

## Test/Build Signals
Build should pass both with and without `CONFIG_FSL_SOC`. With SoC support disabled, object code should not require CPM/QE symbols. With SoC support enabled, symbol resolution should bind to `spi-fsl-cpm.c`, and runtime validation is through the main `fsl_spi` controller's CPM/QE transfer tests.
