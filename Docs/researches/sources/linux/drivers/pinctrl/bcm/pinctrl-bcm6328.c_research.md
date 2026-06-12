# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm6328.c

## Purpose
This file provides BCM6328-specific pinctrl and pinmux support using the shared BCM63xx framework. It describes 32 GPIOs plus additional mux-only groups for HSSPI chip select and USB port control.

## Important APIs/Data Structures
`struct bcm6328_function` stores function name, group list, mode value, and two-bit mux value. `bcm6328_mux[]` maps pin ranges to high, low, or other mux registers. Static `bcm6328_pins`, `bcm6328_groups`, and `bcm6328_funcs` describe pins, groups, and selectable functions. `bcm6328_soc` packages these tables with BCM6328 pinctrl and pinmux ops for `bcm63xx_pinctrl_probe()`.

## Control Flow
Probe calls the common BCM63xx probe with no private data. Pinctrl query callbacks return static table entries. `bcm6328_pinctrl_set_mux()` finds the first pin in the selected group and calls `bcm6328_rmw_mux()` to update the GPIO mode bit for normal GPIO pins and the relevant two-bit mux field. GPIO requests disable all functions on the requested offset by writing mode 0 and mux 0.

## Dependencies
The file depends on `pinctrl-bcm63xx.h`, regmap, pinctrl pin/group/function APIs, and generic pinconf DT mapping. The shared BCM63xx core supplies syscon regmap lookup and optional GPIO child registration.

## Integration Points
The OF compatible is `brcm,bcm6328-pinctrl`. The driver integrates with the BCM63xx common GPIO helper for matching GPIO child nodes and with pinctrl consumers through named groups including LEDs, serial LEDs, Ethernet activity LEDs, PCIe clock request, HSSPI CS1, and USB host/device ports.

## Risks
Some group pin numbers are outside `BCM6328_NUM_GPIOS`, so mode-bit writes are intentionally skipped while mux fields are still programmed. The mux register selection table must remain aligned with pin numbering. Since mux configuration is driven by the first pin in a group, group definitions must ensure that first pin is the hardware selector for the whole group.

## Test/Build Signals
The driver uses `builtin_platform_driver(bcm6328_pinctrl_driver)`. Build signals are successful compilation against shared BCM63xx structures and generic pinctrl APIs. Runtime signals include probe on `brcm,bcm6328-pinctrl`, registration of the common GPIO block, and correct mux writes for both ordinary GPIO pins and mux-only HSSPI/USB groups.
