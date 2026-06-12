# Research: sources/linux/drivers/iio/proximity/irsd200.c

## Purpose
This file implements an I2C/regmap IIO driver for the Murata IRS-D200 PIR proximity sensor. It exposes signed proximity data, sampling frequency, high-pass and low-pass filter configuration, threshold events with running period/count controls, and an own-device IIO trigger for buffered data capture.

## Important APIs/Data Structures
`struct irsd200_data` stores the regmap, allocated regmap fields, and device pointer. `enum irsd200_regfield` names interrupt enable bits and filter selector fields. Availability tables define supported data rates, low-pass frequencies, and fractional high-pass frequencies. The single `IIO_PROXIMITY` channel supports raw, sample frequency, filter frequencies, threshold event specs, and a signed 16-bit scan type.

## Control Flow
Probe allocates the IIO device, creates an I2C regmap, allocates regmap fields, enables `vdd`, performs setup, requires an IRQ, installs a triggered buffer, requests a threaded IRQ, allocates/registers an IIO trigger, then registers the IIO device. Setup disables interrupt sources, enters active mode, clears the threshold count by reading it, and clears status bits. The IRQ thread reads source/status, polls the trigger on data-ready interrupts when a buffer is enabled, derives threshold event direction from upper/lower count nibbles, pushes an IIO event, and clears handled status bits.

## Dependencies
The driver depends on I2C, regmap and regmap fields, regulator enable helpers, IIO events, IIO triggers, triggered buffers, IRQ threading, endian/unaligned helpers, `FIELD_GET`, and `string_choices` for log messages. It requires a hardware IRQ; there is no polling-only mode.

## Integration Points
Device tree compatible is `murata,irsd200`; the supply is `vdd`. IIO userspace can read/write sample frequency and filter settings using the advertised availability lists. Threshold controls map rising events to the upper threshold register, falling events to the lower threshold register, and either-direction events to enable, running period, and running count.

## Risks
Changing sample frequency sleeps for three seconds to satisfy settling guidance, so sysfs writes can block. `irsd200_write_hp_filter()` truncates fractional input and matches only the fractional numerator for zero integer values. Running count values of two or more require a nonzero timer and return `-EPERM` otherwise. The count register resets on read, so the IRQ handler must read it exactly once when deriving event direction.

## Test/Build Signals
Build coverage needs `CONFIG_REGMAP_I2C`, regulator support, IIO events, IIO triggers, and triggered buffers. Functional checks should validate setup register writes, IRQ-required probe failure, raw signed data reads, sample-rate settling behavior, filter availability round trips, threshold event direction for upper/lower/both counts, and buffer-trigger data capture.
