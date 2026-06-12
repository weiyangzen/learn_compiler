# Research: sources/linux/drivers/staging/nvec/nvec_paz00.c

## Purpose
Provides a PAZ00-specific LED class driver for yellow side LEDs on Compal PAZ00/Toshiba AC100 class devices controlled by NVEC OEM commands.

## Important APIs/Data Structures
`struct nvec_led` combines `struct led_classdev` with the parent `nvec_chip`. `NVEC_LED_REQ` is the fixed OEM command template, and `NVEC_LED_MAX` is the maximum brightness.

## Control Flow
Probe obtains the parent NVEC handle, allocates LED state, configures LED classdev fields, registers the LED with devm management, and exposes initial brightness zero. Brightness changes copy the command template, place the brightness in byte 4, submit it asynchronously, and update cached brightness.

## Dependencies
Depends on NVEC parent write APIs, the LED class subsystem, and platform child binding from the MFD parent.

## Integration Points
Instantiated as the `nvec-paz00` MFD child. Userspace controls `/sys/class/leds/paz00-led/brightness`.

## Risks
The command is PAZ00-specific and has no response/error handling. The driver assumes one brightness byte from 0 to 8 is accepted by firmware. Asynchronous writes can fail silently.

## Test/Build Signals
The LED class device `paz00-led` should appear on PAZ00 hardware, and brightness writes from 0 through 8 should issue NVEC OEM commands without probe errors.
