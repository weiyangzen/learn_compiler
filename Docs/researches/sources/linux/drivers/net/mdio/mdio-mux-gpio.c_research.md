# Research: sources/linux/drivers/net/mdio/mdio-mux-gpio.c

## Purpose
Implements an MDIO bus multiplexer controlled by one or more GPIO output lines.

## Important APIs/Data Structures
`struct mdio_mux_gpio_state` stores a GPIO descriptor array and mux handle. The switch callback writes the desired child number as a bitmap through `gpiod_multi_set_value_cansleep`.

## Control Flow
Probe obtains the GPIO array, allocates state, and calls `mdio_mux_init` with no private parent bus so the parent is found from `mdio-parent-bus`. Remove calls `mdio_mux_uninit`.

## Dependencies
Depends on MDIO mux core, OF MDIO, GPIO descriptor APIs, and platform devices.

## Integration Points
Matched by `mdio-mux-gpio` and legacy `cavium,mdio-mux-sn74cbtlv3253`. Child bus `reg` values become GPIO select values.

## Risks
The bitmap width is based on `desired_child` type and assumes child values fit available GPIOs. GPIO operations may sleep. No explicit deselect state is used on remove.

## Test/Build Signals
Build under `CONFIG_MDIO_BUS_MUX_GPIO`. Runtime signals include child `mii_bus` creation, GPIO state changes when different child PHYs are accessed, and successful cleanup through mux uninit.
