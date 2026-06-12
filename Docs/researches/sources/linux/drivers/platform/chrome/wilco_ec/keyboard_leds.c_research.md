# Research: sources/linux/drivers/platform/chrome/wilco_ec/keyboard_leds.c

## Purpose
This file implements Wilco EC keyboard backlight support as an LED class device. It discovers whether the EC supports keyboard LEDs, ensures PWM mode is active, and sends mailbox commands to set brightness percentages.

## Important APIs/Data Structures
`struct wilco_keyboard_leds` stores the Wilco EC pointer and embedded LED class device. `struct wilco_keyboard_leds_msg` is the packed legacy EC command payload for command `0x75`, with subcommands for feature discovery, state get, and state set.

## Control Flow
`wilco_keyboard_leds_init` first calls `kbbl_exist`; if the EC reports status `0xFF`, LED registration is skipped. If present, it allocates LED state, initializes the LED name `platform::kbd_backlight`, max brightness 100, suspend/resume flag, and blocking brightness setter. It calls `kbbl_init`, which reads the current state and either preserves the PWM brightness or switches to PWM mode at the default brightness 0, then registers the LED device.

Brightness changes call `set_kbbl`, which fills a legacy mailbox request with PWM mode and desired percent, sends it, and checks the EC response status.

## Dependencies
The implementation depends on the Wilco EC mailbox API, LED class support, Wilco platform data structures, and devm allocation/LED registration.

## Integration Points
The core Wilco EC probe calls `wilco_keyboard_leds_init` after mailbox setup. Userspace controls brightness through the standard LED sysfs interface.

## Risks
There is no `brightness_get` callback because the file assumes the EC never changes backlight level autonomously after initialization. EC status handling differs between feature detection and command execution; status `0xFF` means absent for feature discovery but any nonzero status is an error for state operations. Brightness values are passed as percentages, so LED class max must remain aligned with EC expectations.

## Test/Build Signals
Build with `CONFIG_WILCO_EC` and LED class support. Test no-LED devices, PWM and non-PWM initial states, set brightness 0 and 100, EC mailbox failures, nonzero EC response status, and LED class registration failure.
