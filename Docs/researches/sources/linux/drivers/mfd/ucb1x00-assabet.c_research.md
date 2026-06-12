# Research: sources/linux/drivers/mfd/ucb1x00-assabet.c

## Purpose
This file is a machine-specific UCB1x00 helper for the Assabet platform. It registers a UCB1x00 child driver that exposes three ADC readings as sysfs attributes and creates a polled `gpio-keys` platform device backed by UCB GPIO lines.

## Important APIs/Data Structures
- `UCB1X00_ATTR()` generates read-only device attributes that enable the ADC, read one channel, disable the ADC, and print the raw value.
- Attributes: `vbatt`, `vcharger`, and `batt_temp`.
- `ucb1x00_assabet_add()` is the UCB child-driver add callback that creates button metadata and registers `gpio-keys`.
- `ucb1x00_assabet_remove()` unregisters the platform child and removes the sysfs attributes.
- `ucb1x00_assabet_driver` plugs into the UCB1x00 custom child-driver registry.

## Control Flow
Module init registers the Assabet UCB driver with `ucb1x00_register_driver()`. When a UCB1x00 core device is present, `ucb1x00_assabet_add()` builds six `gpio_keys_button` entries using `ucb->gpio.base + i`, sets a 50 ms poll interval, registers a `gpio-keys` platform device under the UCB device, and creates the ADC sysfs files. Removal unregisters the key device if registration did not return an error pointer and removes the files in reverse-ish order.

## Dependencies
- UCB1x00 core exported ADC helpers and GPIO base information.
- Linux input event codes, `gpio_keys_platform_data`, platform-device registration, and device attributes.
- A platform where the first six UCB GPIOs correspond to Assabet buttons.

## Integration Points
- Integrates with `ucb1x00-core.c` through `struct ucb1x00_driver`.
- Integrates with the generic `gpio-keys` platform driver by registering a data-only child device.
- Exposes ADC readings through files on the UCB device rather than through IIO or power-supply subsystems.

## Risks
- `device_create_file()` return values are ignored, so partial sysfs creation failures are not reported or unwound.
- `platform_device_register_data()` errors are saved in `dev->priv`, but `ucb1x00_assabet_add()` still returns success.
- The static `buttons[6]` array is shared across instances, so the file assumes a single Assabet-style UCB device.
- The sysfs ADC reads serialize through the UCB ADC mutex, but they can sleep and expose raw unscaled values only.

## Test/Build Signals
- Build requires UCB1x00 core, GPIO keys, input, and platform-device support.
- Runtime signals are the appearance of `vbatt`, `vcharger`, `batt_temp`, and a `gpio-keys` child reporting `BTN_0` through `BTN_5`.
- Testing should verify GPIO base assignment exists in platform data before this driver is used.
