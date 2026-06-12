# Research: sources/linux/drivers/iio/adc/palmas_gpadc.c

## Purpose

This file implements the TI Palmas/TWL603x GPADC as an IIO direct-mode ADC driver. It exposes 16 voltage/temperature channels, supports raw and calibrated processed reads, and maps the Palmas hardware auto-conversion threshold engines into IIO threshold events.

## Important APIs/Data Structures

- `struct palmas_gpadc_info` stores per-channel trim registers, ideal calibration points, computed gain/offset/gain error, and whether a channel is uncalibrated.
- `struct palmas_adc_event` and `struct palmas_gpadc_thresholds` model the two hardware auto-conversion threshold slots and the high/low IIO event values.
- `struct palmas_gpadc` is the runtime state: parent `struct palmas`, IRQs, current-source options, completion, event slots, thresholds, and serialization mutex.
- `palmas_gpadc_iio_info` wires IIO raw reads and event callbacks: `read_raw`, `read_event_config`, `write_event_config`, `read_event_value`, and `write_event_value`.
- `palmas_gpadc_iio_channel[]` defines IN0..IN15 with raw/processed masks and threshold event specs.

## Control Flow

Probe reads platform data or device-tree properties for current-source and delay options, allocates the IIO device, resolves the Palmas parent, requests one software end-of-conversion IRQ plus two auto-conversion IRQs, registers IIO channels, then calibrates all trimmed channels from GPADC trim registers. A normal read locks `adc->lock`, enables GPADC conversion unless the channel is already freerunning for an event, unmasks the software EOC interrupt, starts conversion, waits on `conv_completion`, reads the 12-bit result, optionally applies trim-based calibration, then disables the conversion path. Event enable allocates one of the two hardware AUTO channels, computes threshold raw codes with tolerance compensation, programs threshold and AUTO registers, and IRQ handlers push IIO threshold events.

## Dependencies

The driver depends on the Palmas MFD register helpers (`palmas_read`, `palmas_write`, `palmas_update_bits`, `palmas_bulk_read`), Palmas IRQ translation, Linux IIO event APIs, completions, mutexes, and PM wake IRQ APIs. Device tree compatible is `ti,palmas-gpadc`, with optional `ti,channel0-current-microamp`, `ti,channel3-current-microamp`, and `ti,enable-extended-delay`.

## Integration Points

It integrates below the Palmas MFD parent and above IIO sysfs/event consumers. Threshold interrupts can wake the system when wakeup is enabled. The event path reuses the same channels as direct reads, so `palmas_gpadc_channel_is_freerunning()` avoids tearing down an AUTO channel while clients read a channel involved in threshold monitoring.

## Risks

Only two hardware event slots exist; enabling a third threshold event returns `-EBUSY`. Direct reads and AUTO conversion share hardware, so incorrect event slot state can affect direct reads. Calibration math assumes trim register validity and clamps negative calibrated values to zero, which can hide marginal trim problems. The source snapshot contains duplicated tokens in a few places, including a repeated function parameter in `palmas_gpadc_enable_event_config()` and repeated direction assignment; the repeated parameter is a build risk if present in the compiled tree.

## Test/Build Signals

Build coverage should include `CONFIG_PALMAS_GPADC` or the equivalent IIO ADC selection with Palmas MFD enabled. Runtime smoke tests are reading `in_voltage*_raw`, `in_voltage*_input` or processed attributes, enabling rising/falling threshold events, and confirming IRQ-driven event delivery. Suspend/resume testing should confirm wake IRQ enable/disable only happens for active AUTO events.
