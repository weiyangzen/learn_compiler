# Research: sources/linux/drivers/input/touchscreen/tsc2007_core.c

## Purpose
This file implements the core I2C input driver for TI TSC2007 resistive touch controllers. It reads raw ADC channels over SMBus, converts Z1/Z2 pressure samples into touch resistance, reports input events, and supports both firmware properties and legacy platform data.

## Important APIs/Data Structures
- `tsc2007_xfer()` issues `i2c_smbus_read_word_data()` commands and converts the controller's swapped 12-bit wire format.
- `tsc2007_read_values()` samples Y, X, Z1, Z2, then powers down the ADC and re-enables PENIRQ.
- `tsc2007_calculate_resistance()` computes touch resistance from X, Z1, Z2, and `x_plate_ohms`.
- `tsc2007_soft_irq()` loops while the pen is down, reports `BTN_TOUCH`, transformed position, and `ABS_PRESSURE`, and waits `poll_period` between samples.
- `tsc2007_probe_properties()` and `tsc2007_probe_pdev()` populate state from firmware properties or platform data.

## Control Flow
Probe checks SMBus word-read support, allocates state, reads configuration, initializes the input device, requests a threaded IRQ when available, powers the chip down, registers input, and then configures optional IIO support. On open, the IRQ is enabled and the chip is placed in power-down/PENIRQ mode. The threaded IRQ repeatedly reads samples until pen-up, pressure overflow, `stopped`, or GPIO state indicates release.

## Dependencies
The driver depends on I2C SMBus word reads, input core, touchscreen property parsing, GPIO descriptors for optional pen-down state, wait queues, platform data definitions, and optional IIO integration through `tsc2007_iio_configure()`.

## Integration Points
It binds to `ti,tsc2007`, uses `ti,x-plate-ohms`, `ti,max-rt`, `ti,poll-period`, and fuzz properties, and exposes an input device named `TSC2007 Touchscreen`. Legacy boards can provide init/exit callbacks, pendown callbacks, and IRQ clear callbacks through `struct tsc2007_platform_data`.

## Risks
Without a GPIO or platform pendown callback, pressure of zero is used as a release fallback, which the comments note is less reliable. Misconfigured `x_plate_ohms` prevents probe. The IRQ loop relies on `poll_period` and waitqueue stop handling to avoid runaway polling during close.

## Test/Build Signals
Build with I2C and optionally IIO support. Runtime checks include successful SMBus setup command, input registration, correct pen-down/release reports, and IIO registration when configured. Device-tree validation should cover mandatory `ti,x-plate-ohms`.
