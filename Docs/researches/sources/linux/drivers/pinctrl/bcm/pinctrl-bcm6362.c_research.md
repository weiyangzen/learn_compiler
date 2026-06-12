# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm6362.c

## Purpose
This file provides BCM6362-specific pinctrl/pinmux support using the shared BCM63xx framework. It covers 48 GPIOs, 24 LED-capable pins, Wi-Fi/control pins, and a NAND base-mode group.

## Important APIs/Data Structures
`enum bcm6362_pinctrl_reg` identifies the register class for a function: LED control, mode, control, or base mode. `struct bcm6362_function` records function name, groups, target register, and base-mode mask. Pin descriptors store base-mode masks in `drv_data` for cleanup. `bcm6362_groups`, `bcm6362_funcs`, and `bcm6362_soc` define the SoC's exposed pinctrl model.

## Control Flow
Probe delegates to `bcm63xx_pinctrl_probe()`. `bcm6362_pinctrl_set_mux()` first calls `bcm6362_set_gpio()` for every pin in the target group to clear existing LED, mode, control, or base-mode ownership, then writes the selected function to the appropriate register. GPIO requests use the same cleanup helper.

## Dependencies
The driver depends on the common BCM63xx state, syscon regmap, pinctrl/pinmux callbacks, and generic pinconf DT mapping. It uses `bcm63xx_bank_pin()` to translate pins above the first 32-line bank into control-register bit positions.

## Integration Points
The OF compatible is `brcm,bcm6362-pinctrl`. It exposes GPIO, LED, serial LED, NAND, Wi-Fi/control, and other peripheral functions to pinctrl consumers. GPIO integration is provided by the common BCM63xx helper when a compatible GPIO child node exists under the parent.

## Risks
GPIO cleanup has different semantics for bank 0 and bank 1: bank 0 clears mode/LED bits, while higher pins set control bits to request GPIO. A stale base-mode bit can override individual GPIO settings, so `drv_data` masks on pins must be complete. The switch in set-mux uses function table metadata to choose register behavior, so table errors can affect unrelated mux registers.

## Test/Build Signals
The driver is registered with `builtin_platform_driver(bcm6362_pinctrl_driver)`. Build signals are compatibility with the shared BCM63xx helper and pinctrl operation signatures. Runtime signals include successful probe, GPIO child registration, LED function selection, GPIO reclaim of LED pins, and activation/cleanup of the NAND base mode.
