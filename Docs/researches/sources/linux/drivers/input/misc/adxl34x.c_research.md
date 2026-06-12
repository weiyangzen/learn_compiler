# Research: sources/linux/drivers/input/misc/adxl34x.c

## Purpose
This file is the bus-independent core for Analog Devices ADXL345 and ADXL346 accelerometers. It initializes the sensor, registers an input device, handles IRQs for motion/tap/free-fall/orientation/data-ready events, exposes sysfs controls, and provides suspend/resume hooks used by I2C and SPI wrappers.

## Important APIs and Data Structures
The exported APIs are `adxl34x_probe()`, `adxl34x_pm`, and `adxl34x_groups`. The core depends on `struct adxl34x_bus_ops` for register access.

`struct adxl34x` stores the input device, mutex-protected runtime flags, copied platform data, software and hardware calibration vectors, last saved sample, orientation state, IRQ number, detected model, interrupt mask, FIFO-delay flag, and bus operations. `struct axis_triple` carries X/Y/Z samples.

The default configuration `adxl34x_default_init` supplies tap, activity, inactivity, free-fall, range, rate, event-code, power, FIFO, and watermark defaults when no platform data is supplied.

## Control Flow
`adxl34x_probe()` validates IRQ presence, allocates state and input device, copies platform data or defaults, reads `DEVID`, determines ADXL345 versus ADXL346, configures input capabilities, builds the interrupt mask, registers a threaded IRQ, registers the input device, writes calibration and feature registers, optionally configures ADXL346 orientation support, enables interrupts, and leaves measurement disabled until the input device is opened.

`adxl34x_irq()` reads tap status before clearing interrupt source, handles free-fall, tap/double-tap, activity/inactivity, ADXL346 orientation, and sample reporting. For data-ready or watermark interrupts it reads one or more FIFO samples and reports EV_ABS or EV_REL axis events after software calibration.

The input open/close methods enable or disable measurement depending on suspended/disabled state. Sysfs handlers expose `disable`, `calibrate`, `rate`, `autosleep`, and `position`. Suspend/resume disable or re-enable measurement if the device is open.

## Dependencies
The core depends on Linux input, interrupt, mutex, workqueue/delay, module exports, and platform data from `<linux/input/adxl34x.h>`. It is transport-neutral and only calls the bus operations supplied by `adxl34x-i2c.c` or `adxl34x-spi.c`.

## Integration Points
Bus wrappers call `adxl34x_probe()` and publish `adxl34x_groups` and `adxl34x_pm` from their driver structs. Platform data can customize event types, key codes, thresholds, FIFO mode, watermark, interrupt routing, orientation settings, offsets, and power behavior.

Userspace integrates through the input device named `ADXL34x accelerometer` and through the sysfs attributes installed by `adxl34x_groups`.

## Risks
Many bus operation return values are not checked after initialization, so transient register failures can produce stale samples or partial configuration. `calibrate_store()` bases offsets on the last saved sample and does not parse a requested target value. Orientation event arrays are used only for ADXL346 and depend on valid platform data.

FIFO handling assumes the device reports an accurate FIFO entry count and that the transport delay rules are satisfied. Repeated event generation from tap and activity interrupts depends on correct platform thresholds and interrupt masks.

## Test and Build Signals
Build signals include successful exports consumed by both bus wrappers. Runtime tests should verify model detection, input registration, open/close power transitions, sysfs reads/writes, calibration writes to OFS registers, data-ready and FIFO sample reporting, tap/free-fall/activity events, ADXL346-only orientation events, and suspend/resume behavior while the input device is open and closed.
