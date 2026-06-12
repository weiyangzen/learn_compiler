# Research: sources/linux/drivers/mfd/ocelot-spi.c

## Purpose
This file is the SPI transport driver for externally controlled Ocelot VSC7512-family chips. It configures the chip serial interface, creates SPI-backed regmaps, performs reset and reinitialization, and invokes the Ocelot MFD core.

## Important APIs and Data Structures
`ocelot_spi_regmap_config` defines 24-bit big-endian register addresses, 32-bit native-endian values, register stride/shift, and write flag behavior. `ocelot_spi_regmap_bus` provides custom read/write operations with optional read padding. Exported `ocelot_spi_init_regmap()` creates named regmaps over resource windows. `vsc7512_dev_cpuorg_resource` and `vsc7512_gcb_resource` describe mandatory CPU origin and GCB regmaps. `struct ocelot_ddata` stores padding, dummy buffer, and core regmaps.

## Control Flow
Probe allocates state, computes required SPI read padding from bus speed, sets 8-bit transfers, runs `spi_setup()`, creates CPUORG and GCB regmaps, configures byte order and padding via `ocelot_spi_initialize()`, resets the whole chip, reinitializes SPI because reset clears bus configuration, and calls `ocelot_core_init()`. Regmap reads send the address, optional dummy padding bytes, and receive the value in one SPI transfer array. Writes use `spi_write()` directly.

## Dependencies
The file depends on SPI, regmap custom bus APIs, resource helpers, units macros for MHz calculations, local `ocelot.h`, and exported core functions from `ocelot-core.c`.

## Integration Points
`ocelot_core_init()` depends on `ocelot_spi_init_regmap()` to create regmaps for child register regions. The driver matches SPI ID `vsc7512` and OF compatible `mscc,vsc7512`.

## Risks
Padding calculation assumes a 1 us register access time and must match actual SPI frequency; wrong padding causes `ocelot_spi_initialize()` readback failure. The chip is reset during probe, so any preconfigured state is lost. `ocelot_spi_init_regmap()` copies a base config and sets `reg_base` from resources; incorrect resource sizes or starts propagate to all children. Only VSC7512 resources are present.

## Test and Build Signals
Build with SPI, regmap, and Ocelot MFD core. Runtime validation includes successful IF_CFGSTAT readback, reset poll, post-reset reinitialization, and probing of child devices through the MFD core.
