# Research: sources/linux/drivers/mfd/ocelot.h

## Purpose
This private header defines shared state and function prototypes for the Ocelot MFD core and SPI transport.

## Important APIs and Data Structures
`struct ocelot_ddata` stores the GCB regmap, CPUORG regmap, SPI read padding count, and dummy buffer. It declares `ocelot_chip_reset()`, `ocelot_core_init()`, and SPI-specific `ocelot_spi_init_regmap()`. It also defines little-endian and big-endian byte-order constants and selects `OCELOT_SPI_BYTE_ORDER` based on compile-time CPU endianness.

## Control Flow
The header has no runtime control flow. It supplies the shared contract used by `ocelot-spi.c` to prepare transport state and by `ocelot-core.c` to reset the chip and add children.

## Dependencies
It forward-declares `struct device`, `struct regmap`, and `struct resource`, and includes `linux/kconfig.h` for endianness configuration.

## Integration Points
Included by both Ocelot source files in this group. The exported prototypes connect the namespace-separated core and SPI modules.

## Risks
The shared data structure currently contains SPI-specific fields, so future non-SPI transports may need either unused fields or a split between core and transport-private state. The byte-order selection depends on compile-time CPU endianness, not a runtime bus or firmware property.

## Test and Build Signals
Compile both Ocelot core and SPI modules. Runtime validation is indirect: correct byte-order programming and regmap use in `ocelot-spi.c` and successful child setup in `ocelot-core.c`.
