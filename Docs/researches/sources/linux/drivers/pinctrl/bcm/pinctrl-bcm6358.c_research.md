# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm6358.c

## Purpose
This file implements BCM6358 pinctrl and pinmux data/programming for the shared BCM63xx framework. It controls 40 GPIOs and overlay-style mux bits for EBI, UART, SPI, modem, LED, UTOPIA, clock/reset, PWM sync clock, and system IRQ functions.

## Important APIs/Data Structures
`struct bcm6358_pingroup` wraps a `pingroup` with a `mode_val` overlay mask and a direction bitmap. `struct bcm6358_function` maps function names to group lists. `struct bcm6358_priv` stores a `regmap_field *overlays` for the mode register field. Pin descriptors use `drv_data` to record overlay bits that must be cleared when a pin is reclaimed as GPIO.

## Control Flow
`bcm6358_pinctrl_probe()` allocates private data, calls the shared BCM63xx probe, retrieves the common state, and allocates a regmap field for bits 0-15 of `BCM6358_MODE_REG`. `bcm6358_pinctrl_set_mux()` computes the overlay mask, writes the requested overlay value, and then asks the associated gpiochip to set each affected GPIO direction according to the group direction bitmap. GPIO request enable clears overlay bits associated with the requested pin.

## Dependencies
The file depends on the shared BCM63xx probe and regmap/syscon infrastructure. It also uses `regmap_field_update_bits()` for overlay writes and `pinctrl_find_gpio_range_from_pin()` to coordinate pinmux selections with gpiolib direction callbacks. Generic pinconf DT map handling is used for pin nodes.

## Integration Points
The OF compatible is `brcm,bcm6358-pinctrl`. The driver integrates with common BCM63xx GPIO child registration and actively calls into any registered gpiochip range when mux functions imply input or output direction. The pinctrl interface exposes named groups for major peripheral overlays rather than one mux field per pin.

## Risks
The set-mux loop uses pin/group metadata to derive both overlay masks and GPIO directions; incorrect table ordering or direction bits can drive pins the wrong way. Overlay bits can cover multiple pins, so a GPIO request must clear all conflicting overlay state for that pin. Coordination with the gpiochip depends on a GPIO range being registered when direction updates are attempted.

## Test/Build Signals
The file registers with `builtin_platform_driver(bcm6358_pinctrl_driver)`. Build signals include regmap-field and shared BCM63xx API compatibility. Runtime validation should check probe on `brcm,bcm6358-pinctrl`, allocation of the overlay field, GPIO child registration, and direction changes when selecting output-oriented functions such as LED or clock/reset groups.
