# Research: sources/linux/drivers/iio/adc/sun20i-gpadc-iio.c

## Purpose
This file implements a direct-mode IIO GPADC driver for newer Allwinner sun20i/D1/T113/R329-style platforms. It maps dynamic single-ended voltage channels from firmware, starts single conversions through MMIO registers, waits for channel-data interrupts, and reports raw values plus a fixed 1.8 V reference scale.

## Important APIs/Data Structures
- `struct sun20i_gpadc_iio` holds MMIO base, completion, last configured channel, and a mutex protecting conversion sequences.
- `sun20i_gpadc_adc_read()` programs channel enable and data interrupt enable when the channel changes, enables the ADC, waits for completion, then reads `SUN20I_GPADC_CH_DATA(channel)`.
- `sun20i_gpadc_read_raw()` exposes `IIO_CHAN_INFO_RAW` and `IIO_CHAN_INFO_SCALE`.
- `sun20i_gpadc_alloc_channels()` delegates channel allocation to `devm_iio_adc_device_alloc_chaninfo_se()` using a voltage channel template.
- `sun20i_gpadc_irq_handler()` clears all data interrupt status bits and completes the pending conversion.

## Control Flow
Probe allocates IIO state, initializes lock/completion and `last_channel`, builds channels from firmware, maps the register resource, enables the bus clock, deasserts reset with a devm reset action, requests the IRQ, writes auto-calibration and single-work-mode bits to `SUN20I_GPADC_CTRL`, then registers the IIO device.

Each raw read locks the device, reinitializes completion, reprograms channel/IRQ masks if needed, sets ADC enable, waits up to 10 ms, reads the channel data register on success, and unlocks.

## Dependencies
- Uses platform MMIO resources, clock framework, reset controls, platform IRQs, completion/mutex primitives, and IIO ADC helper channel allocation.
- Hardware configuration is entirely MMIO based; no regmap abstraction is used.

## Integration Points
- Matches only `allwinner,sun20i-d1-gpadc`.
- Channel count and channel numbers are supplied by firmware through the IIO ADC helper path rather than static channel tables.
- Imports the `IIO_DRIVER` namespace for helper APIs.

## Risks
- The IRQ handler clears all data interrupt status bits, so overlapping conversions would be unsafe; the mutex prevents driver-initiated overlap but not external register manipulation.
- `ADC_EN` is set for each read and never explicitly cleared in this file.
- The fixed 1800 mV scale assumes the hardware reference matches the comment.
- Timeout is based on datasheet timing and may need adjustment if clocking or acquisition defaults change elsewhere.

## Test/Build Signals
- Build requires platform, reset, clock, and IIO ADC helper support.
- Runtime tests should cover multiple firmware-defined channels, repeated reads from the same and different channels, timeout behavior with IRQ missing, and reset/clock probe failures.
