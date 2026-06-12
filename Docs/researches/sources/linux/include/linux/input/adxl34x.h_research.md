# Research: sources/linux/include/linux/input/adxl34x.h

## Purpose
Defines platform data and register bit constants for ADXL34x accelerometer input drivers.

## Important APIs/Data Structures
`struct adxl34x_platform_data` captures tap, activity, inactivity, free-fall, data-format, FIFO, orientation, axis mapping, and event-code configuration. Numerous `ADXL_*` macros encode hardware register bits and threshold options.

Structures: `struct adxl34x_platform_data`.
Representative macros/constants: `__LINUX_INPUT_ADXL34X_H__`, `ADXL_SUPPRESS`, `ADXL_TAP_X_EN`, `ADXL_TAP_Y_EN`, `ADXL_TAP_Z_EN`, `ADXL_ACT_ACDC`, `ADXL_ACT_X_EN`, `ADXL_ACT_Y_EN`, `ADXL_ACT_Z_EN`, `ADXL_INACT_ACDC`, `ADXL_INACT_X_EN`, `ADXL_INACT_Y_EN`, `ADXL_INACT_Z_EN`, `ADXL_FULL_RES`, `ADXL_RANGE_PM_2g`, `ADXL_RANGE_PM_4g`, `ADXL_RANGE_PM_8g`, `ADXL_RANGE_PM_16g`.

## Control Flow
Probe programs thresholds and modes from platform data, maps acceleration/orientation/tap events into input events, and configures FIFO or interrupts according to flags.

## Dependencies
- Direct includes: `linux/input.h`.

## Integration Points
Used by ADXL34x bus drivers that report accelerometer gestures and orientation through the input subsystem.

## Risks
This header exposes many raw hardware knobs. Unit mismatches in thresholds/durations or incorrect axis inversion/remapping can make gesture reporting unreliable.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.
