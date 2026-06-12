# Research: sources/linux/arch/mips/include/asm/mach-au1x00/au1550_spi.h

## Purpose
This header provides platform data for the Au1550 PSC SPI controller driver. It describes the controller input clock, chip-select count, and board-defined chip-select activation/deactivation hooks.

## Important APIs/Data Structures
The central data structure is `struct au1550_spi_info` with fields `mainclk_hz`, `num_chipselect`, `activate_cs`, and `deactivate_cs`.

## Control Flow
Board code instantiates `au1550_spi_info` and registers it with the SPI controller driver. The driver uses `mainclk_hz` to calculate serial timings, limits transfers based on `num_chipselect`, and delegates CS assertion/deassertion policy to the provided callbacks.

## Dependencies
The header uses `u32` and `u16` but does not include the type headers itself, so includers must provide those definitions first. It also assumes a PSC SPI driver that understands this platform-data shape.

## Integration Points
It connects the generic PSC SPI engine with board-specific wiring, especially custom GPIO or polarity behavior for chip selects. It is the companion platform contract for the SPI-mode register definitions in `au1xxx_psc.h`.

## Risks
Because chip-select handling is callback-based, board logic can violate SPI timing or polarity expectations without any compile-time signal. The missing explicit type include also makes this header sensitive to include order.

## Test/Build Signals
Build health depends on correct prior inclusion of integer type definitions. Runtime signals are correct SPI clocking, expected number of selectable devices, and reliable CS toggling around transfers.
