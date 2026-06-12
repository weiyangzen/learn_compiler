# Research: sources/linux/drivers/iio/accel/bma400_core.c

## Purpose
This is the shared IIO core for Bosch BMA400. It provides raw acceleration, processed temperature, steps and activity channels, scale/ODR/oversampling controls, tap and generic motion events, step/activity events, triggered buffering, regulator setup, and interrupt handling.

## Important APIs/data structures
`struct bma400_data` stores regmap, device, mutex, mount matrix, power mode, cached sample frequency/OSR/scale, trigger, step/event enable state, event bitmasks, aligned scan buffer, status, and duration buffer. `struct bma400_genintr_info` maps IIO rising/falling events to GEN1/GEN2 interrupt registers. The core exports `bma400_regmap_config` and `bma400_probe()`. IIO integration uses `bma400_channels`, `bma400_info`, `bma400_trigger_ops`, event attributes, and scan masks.

## Control flow
Probe allocates IIO state, runs `bma400_init()`, reads mount matrix, initializes mutex and channels, optionally registers an IRQ-backed trigger and threaded interrupt, sets up a triggered buffer, and registers the IIO device. Initialization enables regulators, verifies chip ID, wakes to normal mode if needed, registers sleep cleanup, initializes scale/frequency tables, caches ODR/OSR/scale, configures INT1 open drain, and selects the variable ODR filter data source. The interrupt handler reads status, disables advanced interrupts on engine overrun, pushes tap/motion/step/activity events, and polls the data-ready trigger when needed.

## Dependencies
The core depends on regmap with cache/volatile/writeable callbacks, regulators, IIO core/events/buffers/triggers, mount matrix, unaligned helpers, mutexes, and `bma400.h`. Bus wrappers provide regmap transport and the device name.

## Integration points
Userspace sees accel raw/scale/sample-frequency/oversampling attributes, temperature processed values, step count and enable, activity processed channels, event controls for magnitude thresholds, tap gestures, steps, and activity, mount matrix ext info, and buffered XYZ or XYZ-plus-temp scans. I2C and SPI wrappers call `bma400_probe()`. IRQ lines feed both events and data-ready trigger polling.

## Risks
The driver maintains cached power mode, ODR, OSR, scale, and event-enable state, so out-of-band register writes can desynchronize sysfs readback. Tap events require normal mode and exactly 200 Hz sample frequency. Interrupt engine overrun disables advanced interrupts and clears event state. The TODO header still mentions unsupported areas despite implemented events, so comments may lag behavior. SPI reads are limited by the transport wrapper to small raw reads.

## Test/build signals
Build signals include regmap callback compilation, namespace export/import, and IIO event/trigger APIs. Runtime signals are regulator enable, chip ID `0x90`, wake to normal mode, valid scale/ODR/OSR attributes, step and activity reads, event enable/read/write paths, IRQ event delivery, triggered buffer samples, and cleanup sleep transition.
