# Research: sources/linux/drivers/platform/chrome/cros_kbd_led_backlight.c

## Purpose
This driver registers the ChromeOS keyboard backlight as an LED class device. It supports two control backends: ACPI methods on systems with a firmware keyboard-light device, and Chrome EC PWM host commands when instantiated as a Chrome EC MFD child.

## Important APIs/Data Structures
`struct keyboard_led` embeds `struct led_classdev` and optionally stores a `struct cros_ec_device`. `struct keyboard_led_drvdata` abstracts backend initialization and brightness callbacks. The ACPI backend uses `KBQC` and `KBCM` methods under `\_SB.KBLT`. The EC backend uses `EC_CMD_PWM_SET_KEYBOARD_BACKLIGHT` and `EC_CMD_PWM_GET_KEYBOARD_BACKLIGHT`.

## Control Flow
Probe chooses the EC PWM backend if the platform device is an MFD cell, otherwise it uses ACPI match data. It allocates the LED object, runs backend init, fills the LED classdev name `chromeos::kbd_backlight`, suspend/resume and conflict flags, max brightness, and backend callbacks, then registers with `devm_led_classdev_register`.

ACPI brightness setting evaluates `KBCM` with the desired integer and reads `KBQC` for current brightness. EC PWM brightness setting builds a Chrome EC command with the requested percent and uses a blocking LED callback because EC I/O may sleep.

## Dependencies
The file depends on LED class, ACPI, platform devices, optional Chrome EC MFD support, Chrome EC command structures, and device match data. The EC backend is compiled as an empty driver-data object when `CONFIG_MFD_CROS_EC_DEV` is disabled.

## Integration Points
The module binds to ACPI `GOOG0002` or platform ID `cros-keyboard-leds`. On EC MFD systems, it retrieves `struct cros_ec_dev` from the parent and talks to the EC directly. LED userspace integration is through the standard LED class hierarchy.

## Risks
ACPI callback errors are logged but the nonblocking `brightness_set` cannot return failure. Returning negative errors from `brightness_get` through an enum type is awkward but common in LED callbacks. The driver treats `-EEXIST` on LED registration as an alternate binding path and returns `-ENODEV`.

## Test/Build Signals
Build both with and without `CONFIG_MFD_CROS_EC_DEV`. Test ACPI method discovery, EC host-command success and failure, brightness range 0-100, LED name conflict behavior, suspend/resume LED class handling, and backend selection for MFD versus ACPI devices.
