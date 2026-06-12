# Research: sources/linux/arch/mips/bcm47xx/leds.c

## Purpose
Contains the BCM47xx board LED database and turns detected board IDs into `gpio_led` platform data registrations.

## Important APIs/Data Structures
- Key functions: `bcm47xx_leds_register()`
- Data structures/types: `struct gpio_led`, `struct gpio_led_platform_data`, `enum bcm47xx_board`
- Notable macros/constants: `BCM47XX_GPIO_LED`, `BCM47XX_GPIO_LED_TRIGGER`, `bcm47xx_set_pdata`, `bcm47xx_set_pdata_extra`

## Control Flow
`bcm47xx_leds_register()` queries the detected board with `bcm47xx_board_get()`, selects one or two static LED arrays through macros, and registers them with `gpio_led_register_device()`. Most of the file is declarative board-to-GPIO mapping rather than algorithmic logic.

## Dependencies
- Headers: `"bcm47xx_private.h"`, `<linux/leds.h>`, `<bcm47xx_board.h>`
- Representative call dependencies: `bcm47xx_leds_register()` -> `bcm47xx_board_get()`, `bcm47xx_set_pdata()`, `bcm47xx_set_pdata_extra()`, `pr_debug()`, `gpio_led_register_device()`

## Integration Points
Called from late BCM47xx platform setup after board detection. Its outputs are consumed by the generic GPIO LED driver.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
