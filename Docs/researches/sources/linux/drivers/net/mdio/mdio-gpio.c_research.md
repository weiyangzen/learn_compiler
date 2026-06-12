# Research: sources/linux/drivers/net/mdio/mdio-gpio.c

## Purpose
Implements a GPIO-backed MDIO bus provider by adapting GPIO descriptors to the generic bitbang MDIO implementation.

## Important APIs/Data Structures
`struct mdio_gpio_info` embeds `struct mdiobb_ctrl` and stores `mdc`, `mdio`, and optional separate `mdo` GPIO descriptors. It supplies `mdiobb_ops` callbacks and registers a bitbang `mii_bus`.

## Control Flow
Probe obtains indexed GPIOs, derives a bus ID from OF alias or platform ID, initializes the bitbang bus, optionally overrides C22 opcodes for `microchip,mdio-smi0`, and registers PHY children through `of_mdiobus_register`. Remove unregisters the bus and frees the bitbang allocation.

## Dependencies
Depends on GPIOLIB, `MDIO_BITBANG`, OF MDIO, platform devices, and GPIO descriptor APIs.

## Integration Points
Matched by `virtual,mdio-gpio` and `microchip,mdio-smi0`. It exposes GPIO lines as a standard `mii_bus`, so ordinary PHY drivers can bind to child nodes.

## Risks
GPIO sleepability means callbacks use `_cansleep` accessors; timing may be slower than hardware MDIO. Optional separate MDO changes direction semantics. Bus IDs from missing aliases fall back to zero.

## Test/Build Signals
Build under `CONFIG_MDIO_GPIO`. Runtime signals include successful GPIO acquisition, bitbang PHY scanning, correct behavior with two-pin and three-pin MDIO wiring, and clean unregister/free on remove.
