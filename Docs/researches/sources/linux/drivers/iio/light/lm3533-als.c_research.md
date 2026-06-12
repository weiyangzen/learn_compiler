# Research: sources/linux/drivers/iio/light/lm3533-als.c

## Purpose
This file implements the ambient light sensor subdriver for the LM3533 MFD. Unlike the pure I2C light drivers nearby, this is a platform driver under an MFD parent. It exposes ALS ADC readings, averaged ADC readings, mapped output-current targets, zone information, and threshold-event controls.

## Important APIs and Data Structures
`struct lm3533_als` stores the parent `struct lm3533`, platform device, IRQ, flags, current zone, and threshold mutex. The driver uses parent MFD accessors `lm3533_read()`, `lm3533_write()`, and `lm3533_update()` instead of regmap or SMBus directly.

The IIO channel table contains one indexed `IIO_LIGHT` channel and three output `IIO_CURRENT` channels. A large set of custom sysfs attributes is generated through `struct lm3533_als_attribute` for per-zone target currents and per-threshold falling, rising, and hysteresis values. `lm3533_als_info` attaches normal attrs, event attrs, and `.read_raw`.

## Control Flow
Probe obtains the parent LM3533 object and platform data, allocates the IIO device, sets its parent to the MFD parent, initializes state, optionally requests the parent IRQ, configures input mode and sense resistor from platform data, enables ALS, and registers the IIO device.

Raw reads route `IIO_LIGHT` to raw or average ADC registers and `IIO_CURRENT` to the target current for the active ALS zone. Zone reads use a cached atomic zone when interrupts are enabled, otherwise they read the zone register. The threaded ISR clears the interrupt by reading the zone, updates the cached zone, and pushes an IIO threshold event.

Threshold writes are serialized by `thresh_mutex` and enforce `falling <= raising` because the device treats the smaller boundary as lower. Remove disables event mode, unregisters IIO, disables ALS, and frees IRQ.

## Dependencies
The driver depends on the LM3533 MFD core, platform-device infrastructure, IRQ handling, IIO events, atomic operations, custom IIO sysfs attributes, and platform data (`struct lm3533_als_platform_data`).

## Integration Points
It binds as platform driver `"lm3533-als"` and module alias `"platform:lm3533-als"`. It integrates with the parent MFD for register access and IRQ number. Userspace integration is mostly sysfs-heavy: ADC values, output current mappings, zone, threshold values, hysteresis, and threshold enable.

## Risks
This driver predates modern devm cleanup patterns and manually frees IRQs on probe failure and remove. The custom event sysfs interface is not the standard modern IIO event callback path, so user tooling may need driver-specific awareness. Interrupt enable state is tracked in a bit flag and hardware register; failed enable/disable paths can leave cached and hardware states temporarily divergent.

## Test/Build Signals
Build requires the LM3533 MFD headers and platform driver registration through `module_platform_driver()`. Runtime validation should include platform data presence, PWM versus analog setup, IRQ and no-IRQ behavior, threshold ordering rejection, zone caching, and remove cleanup. There are no local tests.
