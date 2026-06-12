# Research: sources/linux/arch/arm/mach-orion5x/board-d2net.c

## Purpose
Device-tree sidecar initialization for the LaCie d2 Network family. It mainly sets up board-specific LED GPIO semantics that are not fully described by the generic Orion5x DT support and leaves a warning that flash writes are unsupported.

## Important APIs/Data Structures
Notable callable symbols: `d2net_gpio_leds_init`, `gpio_request`, `gpio_direction_output`, `gpio_free`, `pr_err`, `gpiod_add_lookup_table`, `platform_device_register`, `d2net_init`.
Notable structs/types: `gpio_led`, `gpio_led_platform_data`, `platform_device`, `gpiod_lookup_table`.
Notable constants/macros: `D2NET_GPIO_RED_LED`, `D2NET_GPIO_BLUE_LED_BLINK_CTRL`, `D2NET_GPIO_BLUE_LED_OFF`.

## Control Flow
`d2net_init()` is the only entry point; it requests a CPLD-related GPIO to enable LED blinking semantics, registers a lookup-backed `leds-gpio` platform device, and warns that flash write support has not been implemented.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/init.h`, `linux/platform_device.h`, `linux/pci.h`, `linux/irq.h`, `linux/leds.h`, `linux/gpio.h`, `linux/gpio/machine.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `platform_device_register`.

## Risks
Depends on many best-effort gpio requests; partial failures often only log errors and leave degraded board features.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
