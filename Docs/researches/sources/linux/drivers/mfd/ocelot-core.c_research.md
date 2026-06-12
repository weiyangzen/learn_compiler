# Research: sources/linux/drivers/mfd/ocelot-core.c

## Purpose
This file is the bus-independent MFD core for externally controlled Microchip/MSCC Ocelot VSC7512-family switch chips. It defines child resources, creates missing regmaps for register regions, exposes chip reset, and registers child devices for pinctrl, SGPIO, MIIM, SERDES, and switch functions.

## Important APIs and Data Structures
Exported APIs are `ocelot_chip_reset()` and `ocelot_core_init()` in namespace `MFD_OCELOT`. Resource arrays define register windows for MIIM, PHY, GPIO, SIO, HSIO, ANA, QS, QSYS, REW, SYS, VCAP, and per-port regions. `vsc7512_devs[]` defines child MFD cells with OF compatibles and register resources. `struct ocelot_ddata` is declared in `ocelot.h` and provides `gcb_regmap` for reset and bus-specific regmap creation support.

## Control Flow
`ocelot_chip_reset()` writes the soft reset bit in the GCB regmap and polls until the register self-clears. `ocelot_core_init()` iterates all child cells, ensures each named resource has an associated regmap by calling `ocelot_spi_init_regmap()` when needed, then registers all VSC7512 child devices with `devm_mfd_add_devices()`.

## Dependencies
The file depends on regmap, MFD core, resource helpers, `soc/mscc/ocelot.h`, local `ocelot.h`, and the SPI-specific regmap creation routine from `ocelot-spi.c`.

## Integration Points
`ocelot-spi.c` initializes the hardware, resets the chip, and then calls `ocelot_core_init()`. Child drivers obtain named regmaps or resources for their hardware blocks. OF matching can distinguish the two MIIM cells through `of_reg` and `use_of_reg`.

## Risks
Although described as bus-independent, the current implementation directly calls `ocelot_spi_init_regmap()`, so non-SPI transports need refactoring. `ocelot_core_try_add_regmap()` ignores errors from regmap creation, leaving later child drivers to fail. Static VSC7512 resources limit this file to that layout. Reset affects the entire chip and must be sequenced before child drivers start.

## Test and Build Signals
Build with Ocelot MFD SPI support and child switch/pinctrl/MDIO drivers. Runtime signals include successful reset polling, named regmap creation for all resources, and child device probing with OF node matching.
