# Research: sources/linux/drivers/iio/dac/cio-dac.c

## Purpose
This file implements an IIO output driver for Measurement Computing CIO-DAC ISA devices, including CIO-DAC16, CIO-DAC08, and PC104-DAC06. It exposes up to 16 direct-mode voltage output channels backed by ISA I/O port registers.

## Important APIs/Data Structures
`CIO_DAC_CHAN()` defines each indexed output voltage channel with separate raw read/write support. `struct cio_dac_iio` stores the register map. The `base[]` module parameter supplies ISA I/O base addresses and `module_isa_driver()` binds the driver to each configured instance. `cio_dac_regmap_config` configures 16-bit port registers with 2-byte stride, 16-bit values, and all registers marked precious.

## Control Flow
Probe allocates an IIO device, requests the configured I/O port range, maps it with `devm_ioport_map()`, initializes an MMIO-style regmap over the port mapping, and registers the IIO device with all 16 channel specs. Reads compute the per-channel offset as `channel * 2` and call `regmap_read()`. Writes validate `IIO_CHAN_INFO_RAW` and reject values above 4095 before writing the corresponding DAC register.

## Dependencies
The driver depends on ISA bus registration, I/O port resource management, regmap, and IIO direct mode. It also depends on the user or module loader providing valid `base=` addresses.

## Integration Points
The integration surface is the IIO sysfs raw output interface for 16 voltage channels. Platform discovery is not firmware-based; instances come from the `base` module parameter array. The regmap `precious_reg` callback intentionally prevents cached or debug-style reads from casually touching hardware because reads can trigger device updates depending on the XFER jumper.

## Risks
The hardware only accepts 12-bit values even though regmap values are 16-bit. Wrong base addresses can collide with other ISA devices. Since all registers are precious, unexpected reads are semantically important and may update DAC outputs. There is no scale reporting, so users must know board-specific output ranges externally.

## Test/Build Signals
Driver health is indicated by successful ISA probe and IIO registration. Negative paths include port request failure, I/O mapping failure, and regmap initialization failure. Runtime tests should cover raw read/write per channel, rejection of values above 4095, and behavior when multiple ISA base addresses are supplied.
