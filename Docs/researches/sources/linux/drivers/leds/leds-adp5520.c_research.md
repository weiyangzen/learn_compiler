# Research: sources/linux/drivers/leds/leds-adp5520.c

## Purpose
This driver exposes LEDs provided by the ADP5520 MFD/backlight chip. It uses platform data to configure per-LED flags and registers LED class devices for the ADP5520 LED outputs.

## Important APIs/Data Structures
`struct adp5520_led` contains the `led_classdev`, the parent master device, LED id, and flag settings. The driver relies on `struct adp5520_leds_platform_data`, `struct led_info`, and ADP5520 MFD register helpers such as `adp5520_set_bits()` and `adp5520_clr_bits()`.

## Control Flow
`adp5520_led_prepare()` configures the parent chip based on platform data. Probe validates platform data, allocates an array of `adp5520_led`, fills names/default triggers/flags, assigns `adp5520_led_set()` as the blocking brightness callback, and registers each LED. On partial failure it unregisters already-created LEDs. Remove unregisters each LED.

## Dependencies
It depends on platform data from the MFD child device, the ADP5520 MFD header, platform bus, LED class, and basic kernel allocation helpers.

## Integration Points
The driver is a platform child of the ADP5520 MFD. Platform data defines how many LEDs exist, their names, default triggers, and hardware flags; sysfs brightness maps to ADP5520 enable/disable and current bits.

## Risks
The driver is platform-data based, so missing or inconsistent board data prevents useful probing. Manual registration/unregistration loops must stay aligned with `num_leds`. Hardware flag programming happens up front and is not dynamically revalidated.

## Test/Build Signals
Build requires ADP5520 MFD definitions and LED class. Runtime checks should verify platform data validation, all configured LED names appear, brightness writes update the proper hardware bit, partial probe failure unwinds cleanly, and remove unregisters all devices.
