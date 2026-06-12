# Research: sources/linux/drivers/iio/adc/ltc2497-core.c

## Purpose
This file implements common IIO logic for LTC2496 and LTC2497-family ADC drivers. It provides channel definitions, conversion timing, raw/scale handling, regulator management, optional IIO map registration, and exported probe/remove helpers for transport drivers.

## Important APIs and Data Structures
The core operates on `struct ltc2497core_driverdata` from `ltc2497.h`, which includes the reference regulator, last conversion timestamp, mutex, chip info, previous address, and a transport callback. `ltc2497core_channel` defines 16 single-ended and 16 differential channels. Exported APIs are `ltc2497core_probe()` and `ltc2497core_remove()` in namespace `LTC2497`.

## Control Flow
Raw reads lock the core, call `ltc2497core_read()`, and return the signed value. `ltc2497core_read()` waits for conversion time, triggers a dummy measurement when the address changes or data is outdated, sleeps for conversion when needed, then asks the transport callback for the result and updates `time_prev`. Probe sets the IIO name, channel table, and info, performs an initial default measurement, gets and enables `vref`, registers platform IIO maps, initializes state and lock, and registers IIO. Remove unregisters IIO, maps, and regulator.

## Dependencies
The core depends on IIO, regulator APIs, mutexes, timing helpers, module namespace exports, and a correctly implemented transport `result_and_measure()` callback.

## Integration Points
Transport files `ltc2496.c` and `ltc2497.c` call the exported probe/remove helpers. Platform data can provide IIO maps. Scale is derived from the `vref` regulator and chip resolution plus sign bit.

## Risks
Conversion freshness relies on timestamps and fixed `LTC2497_CONVERSION_TIME_MS`. Address changes require an extra measurement cycle. The transport callback must handle `val == NULL` as a "start/configure measurement" operation. Interruptible sleeps can return `-ERESTARTSYS`.

## Test and Build Signals
Build requires local header consistency and namespace exports. Runtime validation should cover single-ended and differential channels, address changes, repeated reads within and after conversion time, vref scale, platform map registration, and remove cleanup.
