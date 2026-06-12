# Research: sources/linux/drivers/net/can/m_can/tcan4x5x-regmap.c

## Purpose
`tcan4x5x-regmap.c` implements the custom regmap bus for TCAN4x5x SPI transactions. It translates regmap reads/writes into TCAN SPI command frames, defines readable/writable register ranges, and creates the regmap used by `tcan4x5x-core.c`.

## Important APIs/data structures
Key functions are `tcan4x5x_regmap_gather_write()`, `tcan4x5x_regmap_write()`, `tcan4x5x_regmap_read()`, and `tcan4x5x_regmap_init()`. The file uses `struct tcan4x5x_map_buf` and `struct tcan4x5x_buf_cmd` from `tcan4x5x.h`. It defines `tcan4x5x_regmap` with 24-bit registers, 8 pad bits, 32-bit values, big-endian formatting, no cache, access tables, and SPI instruction masks.

## Control flow
Writes copy the formatted regmap register command into the TX buffer, set the command length as a count of 32-bit words, append payload data, and issue one SPI transfer. Reads build a SPI message with either two transfers for half-duplex controllers or one full-duplex transfer that receives into the RX buffer. Full-duplex reads optionally clear outgoing data bytes before transfer. Initialization calls `devm_regmap_init()` with the custom bus, SPI context, and config.

## Dependencies
This file depends on SPI core behavior, regmap bus callbacks, TCAN buffer definitions, and the SPI device's driver data already pointing at `struct tcan4x5x_priv`. It is linked into the composite `tcan4x5x` module by the Makefile.

## Integration points
`tcan4x5x-core.c` calls `tcan4x5x_regmap_init()` during probe. After that, all TCAN device registers, M_CAN registers, and MRAM accesses in the core driver pass through this regmap bus.

## Risks
Maximum raw read/write is 256 bytes, matching the fixed buffer size; larger regmap bulk operations would overflow or be rejected. Half-duplex and full-duplex paths differ, so both controller types need coverage. Register range tables must include every M_CAN register the common class uses; a missing range produces regmap access failures that can look like controller bugs.

## Test/build signals
Build should resolve `tcan4x5x_regmap_init()` inside the composite module. Runtime tests should exercise ID-register reads, interrupt/status writes, M_CAN register access, MRAM bulk reads/writes, half-duplex SPI if available, and absence of regmap access-table warnings.
