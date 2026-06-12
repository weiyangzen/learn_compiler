# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-led.c

## Purpose
This module exposes a Dell WMI-controlled lid/panel-back LED as a Linux LED class device named `dell::lid`, supporting on, off, and firmware blink commands.

## Important APIs/data structures
`struct bios_args` is the packed command/response buffer sent to `DELL_LED_BIOS_GUID`. Command constants select LED on, off, or blink; result constants model firmware failure codes. `struct led_classdev dell_led` registers brightness and blink callbacks.

## Control flow
Initialization checks the WMI GUID, sends an LED-off command as a probe sanity test, then registers the LED device. Brightness writes map `LED_OFF` to `CMD_LED_OFF` and all nonzero brightness to `CMD_LED_ON`. Blink requests convert millisecond delays to Dell's 125 ms eighth-second units, clamp each side to 1-255, update the caller's delays, and send `CMD_LED_BLINK`. Exit unregisters the LED and turns it off.

## Dependencies
It depends on legacy `wmi_evaluate_method()`, ACPI object buffers, the LED class subsystem, and module WMI alias matching.

## Integration points
The Linux LED class exposes sysfs and trigger integration under `dell::lid`. Firmware method ID 1 under `F6E4FE6E-909D-47cb-8BAB-C9F6F2F8D396` is the hardware boundary.

## Risks
Firmware return codes are passed upward mostly as raw values, not translated to standard errno. The code assumes the returned ACPI buffer contains a full `struct bios_args`.

## Test/build signals
Build requires WMI and LED class support. Runtime signals are successful GUID detection, `led_off()` returning zero during init, the `dell::lid` LED appearing, and blink delays rounded to multiples of 125 ms.
