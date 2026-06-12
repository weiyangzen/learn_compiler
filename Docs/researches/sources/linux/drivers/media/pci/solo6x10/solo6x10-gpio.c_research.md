# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-gpio.c

## Purpose
This file initializes SOLO6x10 GPIO lines for video reset, video-internal pins, relay outputs, and external input pins. When `CONFIG_GPIOLIB` is enabled, it registers a Linux GPIO chip exposing relays and inputs while hiding the internal low GPIOs.

## Important APIs and Data Structures
`solo_gpio_mode()`, `solo_gpio_set()`, and `solo_gpio_clear()` are low-level register helpers for `SOLO_GPIO_CONFIG_0`, `SOLO_GPIO_CONFIG_1`, and `SOLO_GPIO_DATA_OUT`.

`solo_gpio_config()` applies the board-level policy: reset video GPIOs 4 and 5, set GPIO 0-3 to internal video mode, set GPIO 8-15 as relay outputs, clear relays, and set GPIO 16-31 as inputs.

Under gpiolib, `solo_dev->gpio_dev` is configured as a 24-line `gpio_chip`; exported offset 0 maps to hardware GPIO 8, so offsets 0-7 are relays and offsets 8-23 are inputs.

## Control Flow
`solo_gpio_init()` calls `solo_gpio_config()` unconditionally. With gpiolib, it then fills `gpio_chip` fields, assigns get/set/get_direction callbacks, and registers the chip with `gpiochip_add_data()`.

`solo_gpiochip_get_direction()` reads the matching hardware config register and returns input for mode 0, output for mode 1, and `-1` for other internal modes. `solo_gpiochip_get()` reads `SOLO_GPIO_DATA_IN`, shifted by 8 to account for the exported offset mapping. `solo_gpiochip_set()` sets or clears relay output bits through the low-level helpers.

`solo_gpio_exit()` removes the gpiochip if registered, clears video reset bits 4 and 5, and reapplies the default GPIO configuration.

## Dependencies
The file depends on SOLO register definitions and helpers from `solo6x10.h`, kernel delay helpers, and optionally gpiolib. It relies on the board-specific interpretation of GPIO bit positions embedded in comments and masks.

## Integration Points
GPIO setup is an early board-initialization dependency for video decoder reset and relay/input exposure. The optional gpiochip becomes a userspace-visible integration point for relays and alarm inputs. Exit handling tries to leave the board in the same default state as initialization.

## Risks
Register updates are read-modify-write without a dedicated GPIO lock, so concurrent gpiochip set/get-direction callers and internal reconfiguration could race. `solo_gpiochip_set()` does not reject offsets corresponding to input GPIOs, so callers can request writes outside the intended relay range. The comment warns that GPIO 0-3 are used for video; accidental mask changes could break capture hardware.

## Test and Build Signals
Build signals differ with `CONFIG_GPIOLIB`; without it, only board setup and cleanup compile. Runtime validation includes relay GPIOs appearing as 24 exported lines, offsets 0-7 driving output bits 8-15, offsets 8-23 reflecting input bits 16-31, and video reset/configuration completing without capture loss.
