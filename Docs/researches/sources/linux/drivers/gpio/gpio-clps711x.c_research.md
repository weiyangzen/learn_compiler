# Research: sources/linux/drivers/gpio/gpio-clps711x.c

## Purpose
Generic GPIO platform driver for CLPS711X/EP7209-style GPIO ports, using separate data and direction resources and OF alias numbering to distinguish port behavior.

## Important APIs and Data Structures
Uses a single `gpio_generic_chip` allocated per platform device. The probe configures `gpio_generic_chip_config` with byte-wide registers. Direction polarity depends on the OF alias ID.

## Control Flow
`clps711x_gpio_probe()` requires an OF node and a `gpio` alias ID from 0 to 4. It maps resource 0 as data and resource 1 as direction. For port D alias 3 it uses `dirin` because direction logic is inverted; all other ports use `dirout`. It initializes the generic chip, limits port E alias 4 to three GPIOs, sets dynamic base, and registers the chip.

## Dependencies
Depends on OF aliases, platform MMIO resources, and the generic GPIO helper library.

## Integration Points
OF compatible is `cirrus,ep7209-gpio`. Integration is through standard gpiochip registration, with port-specific behavior inferred from the `gpio` alias index rather than match data.

## Risks
Probe fails without a valid alias ID, so board descriptions must provide aliases. Only port E adjusts `ngpio`; other ports inherit the generic helper's default. Direction polarity is hard-coded by alias ID, making incorrect aliases a functional bug.

## Test and Build Signals
Build requires GPIO generic and platform OF support. Runtime tests should verify alias IDs 0 through 4, port D direction inversion, port E line count, and byte register access.
