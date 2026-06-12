# Research: sources/linux/drivers/fpga/ice40-spi.c

## Purpose
This SPI FPGA manager programs Lattice iCE40 SRAM through slave SPI. It controls reset and observes CDONE GPIO to implement the manager state, initialization, data write, and activation sequence.

## Important APIs/Data Structures
`struct ice40_fpga_priv` stores the SPI device plus `reset` and `cdone` GPIO descriptors. `ice40_fpga_ops` implements `state`, `write_init`, `write`, and `write_complete`. Constants define supported SPI speed range, reset/housekeeping delays, and trailing activation padding bytes.

## Control Flow
Probe validates SPI speed and CPHA mode, obtains CDONE and reset GPIOs, then registers a devm FPGA manager. `write_init` rejects partial reconfiguration, locks the SPI bus, asserts reset and chip select with a short delay, releases reset, verifies CDONE deasserted, waits for housekeeping, and unlocks the bus. `write` sends the bitstream with `spi_write()`. `write_complete` verifies CDONE asserted and sends zero padding to activate the image.

## Dependencies
The file depends on SPI core, GPIO descriptors, OF/SPI device matching, and the FPGA manager core. Board description must provide `cdone` and `reset` GPIOs and an SPI speed within the iCE40 range.

## Integration Points
It registers as an SPI driver with compatible `lattice,ice40-fpga-mgr` and id `ice40-fpga-mgr`. The FPGA manager framework calls its ops when a region or direct manager user loads firmware.

## Risks
Incorrect SPI mode or speed can corrupt configuration, so probe rejects CPHA and out-of-range speeds. Reset timing depends on bus locking and chip-select behavior. The driver does not support partial reconfiguration.

## Test/Build Signals
Build signals include SPI, GPIO, and FPGA manager support. Runtime signals include a registered manager named `Lattice iCE40 FPGA Manager`, CDONE state transitions, successful firmware load through `fpga_mgr_load()`, and errors when CDONE fails to deassert/assert.
