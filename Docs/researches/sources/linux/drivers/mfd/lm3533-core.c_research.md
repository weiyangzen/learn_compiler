# Research: sources/linux/drivers/mfd/lm3533-core.c

## Purpose
This is the core I2C MFD driver for the TI LM3533 lighting controller. It manages the chip enable GPIO, boost configuration, register access helpers, output routing sysfs attributes, and child devices for ALS, backlights, and LEDs.

## Important APIs/Data Structures
`struct lm3533` stores device, regmap, IRQ, enable GPIO, and child-presence flags. Exported helpers `lm3533_read()`, `lm3533_write()`, and `lm3533_update()` wrap regmap access. Platform data determines boost settings and child instances; static MFD cell arrays describe ALS, two backlights, and four LED devices.

## Control Flow
Probe allocates state, creates an I2C regmap with readable/volatile/precious register filters, stores device and IRQ, then calls `lm3533_device_init()`. Initialization requires platform data, gets and asserts the HWEN GPIO, applies boost frequency and OVP, adds child devices based on platform data, and creates output-routing sysfs attributes. Remove tears down sysfs, children, and disables the chip.

## Dependencies
It depends on I2C, regmap, GPIO descriptors, MFD core, sysfs attributes, and LM3533 platform data definitions.

## Integration Points
Child drivers bind to `lm3533-als`, `lm3533-backlight`, and `lm3533-leds`. Sysfs output attributes configure HVLED-to-backlight and LVLED-to-LED routing.

## Risks
The driver requires legacy platform data; without it probe fails. Child initialization return values are not all propagated before sysfs creation, so failed optional child registration may only log errors.

## Test/Build Signals
Runtime signals include successful HWEN GPIO acquisition, boost register writes, child devices matching platform data counts, and visible output routing sysfs files when backlight or LED children exist.
