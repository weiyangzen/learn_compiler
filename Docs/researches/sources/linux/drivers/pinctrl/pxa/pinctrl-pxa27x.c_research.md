# Research: sources/linux/drivers/pinctrl/pxa/pinctrl-pxa27x.c

## Purpose
This file supplies the PXA27x-specific pin/function table and platform probe wrapper for the shared PXA2xx pinctrl implementation. It covers a larger PXA27x pin set with alternate functions for UART, SSP, CIF, LCD, keypad, MMC, AC97, USB, memory, and other blocks.

## Important APIs and Data Structures
The central data structure is `pxa27x_pins[]`, an array of `struct pxa_desc_pin` entries built from the shared PXA macros. `pxa27x_pinctrl_probe()` maps hardware resources and invokes `pxa2xx_pinctrl_init()`. The OF match table advertises `marvell,pxa27x-pinctrl`.

## Control Flow
Probe maps the alternate-function, direction, supplemental direction, and sleep-state resources, derives arrays of register-bank base pointers, then passes those arrays and the pin table to the shared initializer. The platform driver registers through `module_platform_driver()`.

## Dependencies
The driver depends on platform resource mapping, OF matching, the shared PXA2xx pinctrl core, and the PXA2xx register model for alternate-function, direction, and sleep-state programming.

## Integration Points
The source integrates with kbuild through `CONFIG_PINCTRL_PXA27X`, with Device Tree through the compatible string, and with the shared implementation through `pxa2xx_pinctrl_init()`. Downstream pinctrl states refer to function names from the table and one-pin group names like `P117`.

## Risks
The pin table is dense and contains repeated function names with different directions/alternate values; incorrect entries would affect only specific peripherals and may evade compile-time checks. Register resource ordering and bank pointer derivation are critical. The shared implementation creates one group per pin, so multi-pin peripheral states rely on DT selecting multiple one-pin groups.

## Test and Build Signals
Build validation requires the shared PXA2xx object. Runtime validation should cover representative muxes from each large function family, GPIO input/output direction, and sleep-state pinconf on a PXA27x target or detailed emulator/hardware test setup.
