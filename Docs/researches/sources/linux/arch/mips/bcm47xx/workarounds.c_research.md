# Research: sources/linux/arch/mips/bcm47xx/workarounds.c

## Purpose
Applies board-specific BCM47xx hardware workarounds, currently focused on forcing USB power GPIOs high on selected Netgear boards.

## Important APIs/Data Structures
- Key functions: `bcm47xx_workarounds_enable_usb_power()`, `bcm47xx_workarounds()`
- Data structures/types: `enum bcm47xx_board`

## Control Flow
`bcm47xx_workarounds()` switches on the detected board and delegates to `bcm47xx_workarounds_enable_usb_power()`, which requests a GPIO as output-high and then releases it.

## Dependencies
- Headers: `"bcm47xx_private.h"`, `<linux/gpio.h>`, `<bcm47xx_board.h>`, `<bcm47xx.h>`
- Representative call dependencies: `bcm47xx_workarounds_enable_usb_power()` -> `gpio_request_one()`, `pr_err()`, `gpio_free()`; `bcm47xx_workarounds()` -> `bcm47xx_board_get()`, `bcm47xx_workarounds_enable_usb_power()`, `workaround()`

## Integration Points
Called from late BCM47xx setup after GPIO infrastructure and board identification are available.

## Risks
- Board-specific GPIO actions can change real hardware state early, so a wrong GPIO number has immediate hardware-side effects.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
