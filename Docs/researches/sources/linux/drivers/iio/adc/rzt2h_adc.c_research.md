# Research: sources/linux/drivers/iio/adc/rzt2h_adc.c

## Purpose

This file implements a Renesas RZ/T2H and RZ/N2H ADC IIO driver for direct single-channel voltage conversions. It uses an interrupt completion path, performs calibration on runtime resume, and builds channels from firmware ADC channel child data.

## Important APIs and Data Structures

- `struct rzt2h_adc` stores MMIO base, device pointer, completion, mutex, parsed channels, channel count, and maximum channel index.
- `rzt2h_adc_read_single()` enables runtime PM, selects one channel, starts single conversion, waits for completion, reads `ADDR(ch)`, and stops conversion.
- `rzt2h_adc_calibrate()` drives the calibration control bit, polls for ready, and checks calibration error state.
- `rzt2h_adc_parse_properties()` allocates channel specs through `devm_iio_adc_device_alloc_chaninfo_se()`.
- `rzt2h_adc_isr()` is a minimal conversion-completion interrupt handler.

## Control Flow

Probe allocates the IIO device, initializes completion and mutex, parses firmware channels, maps registers, enables runtime PM autosuspend, requests the named `adi` IRQ, and registers the direct-mode IIO device. On `IIO_CHAN_INFO_RAW`, the driver resumes runtime PM, locks the ADC, enables only the requested channel in `ADANSA0`, starts single conversion with end-of-conversion interrupt enabled, waits up to one microsecond-equivalent jiffies for completion, reads the result register, stops the ADC, unlocks, and autosuspends. Runtime resume waits briefly after module-stop release and recalibrates hardware before use.

## Dependencies

The driver depends on platform MMIO, named IRQ lookup, runtime PM, IIO core, IIO ADC helper channel parsing, completions, mutexes, and polling helpers. Scale is fixed in the driver as 1800 mV over 12 bits.

## Integration Points

The OF compatible is `renesas,r9a09g077-adc`. The interrupt must be named `adi`. IIO exposes raw and scale attributes for firmware-selected voltage channels and operates in `INDIO_DIRECT_MODE`.

## Risks

The conversion wait is intentionally very short and may be sensitive to jiffy granularity and IRQ latency. Calibration runs on every runtime resume and can make ordinary reads fail if hardware reports calibration error. The parsed `max_channels` is tracked but not used to program a hardware limit, so firmware validation relies on helper allocation and register addressing expectations. There is no buffered mode or fallback polling path.

## Test and Build Signals

Build with platform, PM runtime, IIO, and interrupt support. Runtime checks should cover firmware channel parsing, named IRQ presence, raw reads on multiple channels, fixed scale reporting, calibration success/failure, timeout behavior when IRQ completion is absent, and autosuspend/resume between repeated direct reads.
