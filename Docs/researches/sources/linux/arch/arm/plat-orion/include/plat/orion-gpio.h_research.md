# Research: sources/linux/arch/arm/plat-orion/include/plat/orion-gpio.h

## Purpose
This header defines the public Orion-specific GPIO API on top of generic gpiolib. It exposes controller initialization plus a few platform-only helpers for pin validity, unused-pin setup, and hardware blinking.

## Important APIs/data structures
- Public helper APIs:
  - `orion_gpio_set_unused`
  - `orion_gpio_set_blink`
  - `orion_gpio_led_blink_set`
  - `orion_gpio_set_valid`
  - `orion_gpio_init`
- GPIO capability flags:
  - `GPIO_INPUT_OK`
  - `GPIO_OUTPUT_OK`
- Uses `struct gpio_desc` for LED blink integration and `irqdomain` types for IRQ mapping support.

## Control flow
- Intended usage pattern:
  1. platform code calls `orion_gpio_init` to register a GPIO bank and its IRQ mapping
  2. MPP or board setup code calls `orion_gpio_set_valid` to declare which lines may operate as GPIO
  3. optional board hygiene calls `orion_gpio_set_unused`
  4. runtime users can enable hardware blink through `orion_gpio_set_blink` or the LED-specific helper
- The separation between initialization and validity marking reflects the hardware reality that not every MPP pin is always usable as GPIO.

## Dependencies
- Includes `<linux/init.h>`, `<linux/types.h>`, and `<linux/irqdomain.h>`.
- Implemented by `gpio.c`.
- Interacts conceptually with `mpp.c`, which determines valid GPIO capability from pinmux selection.

## Integration points
- This header is the interface contract between platform pinmux setup and the GPIO driver implementation.
- `orion_gpio_led_blink_set` integrates the GPIO controller with the LED subsystem's blink callbacks.
- `orion_gpio_init` integrates the controller into both gpiolib and the IRQ subsystem.

## Risks
- The API exposes global pin numbers, which can be error-prone when multiple banks are present.
- Correctness of `orion_gpio_set_valid` depends on platform code remembering to call it after MPP setup.
- The LED blink helper assumes the descriptor maps onto an Orion GPIO that actually supports the blink register semantics.

## Test/build signals
- Build requires the implementation file to be included by Kbuild when `CONFIG_GPIOLIB` is enabled.
- Functional tests should verify:
  - invalid pins are rejected before use
  - blink helpers change hardware state
  - IRQ mapping through `to_irq` works after initialization
