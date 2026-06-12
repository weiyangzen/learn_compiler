# Research: sources/linux/drivers/leds/leds-88pm860x.c

## Purpose
This file implements LED support for Marvell 88PM860x/PM8606 MFD hardware. It registers one LED class device per platform child and controls PWM/current/blink registers through the parent chip interface.

## Important APIs/Data Structures
`struct pm860x_led` contains a `led_classdev`, parent I2C client, `pm860x_chip`, mutex, port id, ISINK, register addresses, blink mask, and cached brightness fields. Key routines are `led_power_set()`, `pm860x_led_set()`, optional `pm860x_led_dt_init()`, `pm860x_led_probe()`, and `pm860x_led_remove()`.

## Control Flow
Probe obtains parent MFD data, platform data or DT properties, register resources, and per-port blink masks. It initializes brightness state, assigns `pm860x_led_set()` as the blocking brightness callback, and registers the LED class device. Brightness writes scale LED core brightness to the chip PWM field, power up the correct LED port when transitioning from off, program control/blink bits, and power down when transitioning to zero.

## Dependencies
It depends on the 88PM860x MFD core, platform resources, I2C register helpers from the MFD header, OF when configured, mutexes, and the LED class.

## Integration Points
The driver is bound as `platform:88pm860x-led` below the MFD parent. Device tree or platform data supplies LED names, ports, and ISINK choices; sysfs brightness reaches the MFD register map.

## Risks
Port-to-register and blink-mask selection is hard-coded, so incorrect platform resources can drive the wrong sink. Power transitions depend on cached `current_brightness`; desynchronization after external register changes could leave outputs powered unexpectedly.

## Test/Build Signals
Build requires the PM860x MFD and LED class. Runtime validation includes successful child probe, correct LED naming from platform/DT data, off-to-on power sequencing, PWM updates, and clean unregister/power-off on remove.
