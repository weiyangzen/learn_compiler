# Research: sources/linux/drivers/net/wan/slic_ds26522.c

## Purpose
`slic_ds26522.c` is an SPI driver that detects and configures a Maxim DS26522 line interface/framer device, with the implemented configuration targeting E1 operation.

## Important APIs/data structures
The file uses a module-global `struct spi_device *g_spi`, SPI transfer helpers, bit-reversal helpers, and register constants from `slic_ds26522.h`. `slic_write()` and `slic_read()` encode DS26522 addresses and data using bit-reversed wire format. `slic_ds26522_driver` is the registered SPI driver with OF and SPI ID match tables.

## Control flow
Probe stores the SPI device, sets `bits_per_word` to 8, reads the product ID register, and returns success without configuring if the ID does not match the expected DS26522 pattern. On a matching device, `slic_ds26522_init_configure()` writes global clock registers, asserts and deasserts global LIU/framer resets, resets RX/TX paths, clears receive framer, transmit framer, LIU, and BERT register ranges, then calls `ds26522_e1_spec_config()` to enable E1 receive/transmit framers, set HDB3/CCS-related registers, configure 2.048 MHz I/O clocks, set E1 alignment defaults, configure 75-ohm LIU settings, and enable transmit output.

## Dependencies
The driver depends on the SPI core, OF matching, Linux bit-reversal helpers, delay helpers, module infrastructure, and DS26522 register definitions in the paired header.

## Integration points
It binds to SPI devices named `ds26522` or OF compatible `maxim,ds26522`. The driver configures the line chip but does not expose a netdevice itself; it is a board-support component for WAN hardware needing the DS26522 framer.

## Risks
Probe returns success when product code detection fails, which may hide miswired or wrong hardware. SPI write/read return values are ignored, so transfer failures are not propagated. Only E1 configuration is implemented despite header constants for T1/E1 distinctions. The global `g_spi` is assigned but unused locally.

## Test/build signals
Signals include SPI binding, product ID recognition, the `DS26522 cs%d configured` log, visible SPI register traffic, and no build errors against the register macros in `slic_ds26522.h`.
