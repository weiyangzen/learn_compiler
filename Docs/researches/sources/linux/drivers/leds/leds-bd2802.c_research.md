# Research: sources/linux/drivers/leds/leds-bd2802.c

## Purpose
This I2C driver supports the ROHM BD2802 RGB LED controller. It exposes two RGB LEDs as six separate LED class devices and includes legacy advanced configuration sysfs controls.

## Important APIs/Data Structures
`struct bd2802_led` stores platform data, I2C client, reset GPIO, an `rw_semaphore`, per-RGB state, six classdevs, and advanced configuration fields. `struct led_state` tracks on/blink bits per color. Macros generate register attributes and per-color brightness/blink callbacks.

## Control Flow
Probe gets platform data and reset GPIO, powers/resets the chip, configures default current/wave settings, creates advanced config files, and registers six class devices. Brightness callbacks take the write semaphore, update state, and call `bd2802_turn_on()` or `bd2802_turn_off()`. Blink callbacks set per-color blink state and wave pattern. Suspend resets the chip; resume restores remembered state and replays active outputs.

## Dependencies
It depends on I2C, platform data in `linux/leds-bd2802.h`, GPIO descriptors, delays, PM callbacks, sysfs device attributes, semaphores, and LED class.

## Integration Points
Board data supplies names and configuration. User space sees six standard LEDs plus driver-specific sysfs attributes such as advanced configuration and wave pattern.

## Risks
The driver has large manual registration/unwind paths and legacy custom sysfs. Reset GPIO polarity and suspend/resume state replay are easy places for regressions. Separate class devices for RGB components can produce inconsistent combined color if writes interleave.

## Test/Build Signals
Build requires I2C, GPIO, PM, and LED class. Runtime validation should cover six LED registrations, brightness and blink for each color, advanced config file creation/removal, suspend/resume state restore, and probe-error unwind.
