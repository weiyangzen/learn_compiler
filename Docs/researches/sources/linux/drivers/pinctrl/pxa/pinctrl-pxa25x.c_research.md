# Research: sources/linux/drivers/pinctrl/pxa/pinctrl-pxa25x.c

## Purpose
This file supplies the PXA25x-specific pin/function table and platform probe wrapper for the shared PXA2xx pinctrl implementation. It enumerates GPIO-only and alternate-function-capable pins 0 through 84.

## Important APIs and Data Structures
The main data object is `pxa25x_pins[]`, an array of `struct pxa_desc_pin` built with `PXA_GPIO_ONLY_PIN()`, `PXA_GPIO_PIN()`, `PXA_PINCTRL_PIN()`, and `PXA_FUNCTION()`. The operational entry point is `pxa25x_pinctrl_probe()`, which calls the shared `pxa2xx_pinctrl_init()`.

## Control Flow
Probe maps the alternate-function, direction, and sleep-state register resources, derives per-bank base pointers for GAFR, GPDR, and PGSR-style arrays, and passes them with the PXA25x pin table to the shared initializer. Module/platform registration binds the probe to `marvell,pxa25x-pinctrl`.

## Dependencies
The file depends on the shared PXA2xx header and implementation, platform resource mapping, OF platform matching, and pinctrl core definitions. Hardware resource ordering is part of the probe contract.

## Integration Points
It integrates with Device Tree through the `marvell,pxa25x-pinctrl` compatible and with the common PXA2xx engine through `pxa2xx_pinctrl_init()`. The shared engine converts every described pin into a one-pin group and builds the function-to-group table dynamically.

## Risks
The alternate-function table must match the PXA25x datasheet exactly, including direction bits and alternate-function numbers. Resource index assumptions are fragile: a mismatched DT resource order can program the wrong register bank. Pointer arithmetic uses the size of pointer objects in the existing code, so this deserves build/runtime scrutiny against expected register spacing.

## Test and Build Signals
Build signals include successful linkage with `pinctrl-pxa2xx.o`. Runtime validation includes probe on a PXA25x platform, visible pin groups/functions, muxing common UART/MMC/LCD/SSP functions, and reading/writing low-power sleep-state pinconf.
