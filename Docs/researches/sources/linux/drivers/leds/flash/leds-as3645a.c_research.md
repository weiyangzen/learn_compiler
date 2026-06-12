# Research: sources/linux/drivers/leds/flash/leds-as3645a.c

## Purpose
This I2C driver supports AMS AS3645A, LM3555, and compatible flash controllers. It exposes a flash/assist LED through the LED flash class, a separate indicator LED through the normal LED class, and optional V4L2 flash/indicator subdevices.

## Important APIs/Data Structures
- `struct as3645a` stores I2C client, parsed config, mutex, flash and indicator class devices, V4L2 handles, and child fwnodes.
- `struct as3645a_config` stores flash timeout/current, assist current, indicator current, voltage reference, and peak current settings.
- Register helpers `as3645a_write` and `as3645a_read` access hardware over SMBus/I2C.
- Flash callbacks are in `as3645a_led_flash_ops`: brightness, timeout, strobe, and fault operations.
- Normal LED callbacks are `as3645a_set_indicator_brightness` and `as3645a_set_assist_brightness`.

## Control Flow
Probe requires firmware description, allocates state, parses child nodes with `reg` values `AS_LED_FLASH` and `AS_LED_INDICATOR`, reads required current/timeout properties, detects the chip, initializes mutex state, programs setup registers, registers indicator and flash LED class devices, and registers V4L2 subdevices. Remove disables external torch mode, releases V4L2 devices, unregisters LED class devices, destroys the mutex, and drops fwnode references.

## Dependencies
The driver depends on I2C, firmware child nodes, LED class/flash class, mutexes, and optional V4L2 flash LED class. Kconfig requires `I2C` and uses the V4L2 flash dependency guard.

## Integration Points
The OF compatible is `ams,as3645a`; the I2C id is `as3645a`. Child nodes are distinguished by `reg`: `0` for flash and `1` for indicator. Required properties include flash `flash-timeout-us`, `flash-max-microamp`, `led-max-microamp`, and indicator `led-max-microamp`; optional flash properties include `voltage-reference` and `ams,input-max-microamp`.

## Risks
Both flash and indicator child nodes are required even though the indicator path logs a warning before failing. Current and timeout values must fit device encoding ranges. Error paths must drop fwnode references and unregister the indicator if flash registration fails. V4L2 setup failure unwinds the LED registrations.

## Test/Build Signals
Build with `CONFIG_LEDS_AS3645A`. Runtime signals include successful I2C chip detection, indicator and flash LED class devices, V4L2 flash and indicator devices when enabled, register writes for current/timeout/strobe operations, and fault reporting from `AS_FAULT_INFO_REG`.
