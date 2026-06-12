# Research: sources/linux/drivers/iio/adc/aspeed_adc.c

## Purpose

This file implements the platform IIO ADC driver for Aspeed AST2400, AST2500, AST2600 ADC0/ADC1, and AST2700 ADC0/ADC1 controllers. It exposes voltage channels with raw, scale, offset, and sampling-frequency attributes, handles SoC-specific clock dividers, trimming, compensation, reference selection, optional battery sensing, reset control, and direct register debug reads.

## Important APIs and Data Structures

- `struct aspeed_adc_model_data` captures per-SoC sampling limits, fixed reference, init wait requirement, prescaler need, battery-sensing support, scaler width, channel count, and trim location.
- `struct aspeed_adc_data` stores device state, MMIO base, clock hardware, reset control, reference voltage, sample period, compensation value, and battery gain.
- `aspeed_adc_iio_channels` and `aspeed_adc_iio_bat_channels` provide normal and battery-sensing channel tables.
- `aspeed_adc_set_sampling_rate()` programs the ADC scaler clock and records sample period.
- `aspeed_adc_read_raw()` handles raw samples, compensation offset, scale, and sample frequency.
- `aspeed_adc_vref_config()`, `aspeed_adc_set_trim_data()`, and `aspeed_adc_compensation()` perform hardware setup before registration.

## Control Flow

Probe allocates the IIO device, maps registers, registers a fixed divider and optional prescaler/scaler clocks, gets and deasserts reset, configures reference voltage, loads trim data from the syscon node, parses battery-sensing mode, enables the scaler clock, sets the default sampling rate, enables the ADC engine, optionally waits for the initial sequence ready bit, computes compensation by averaging channel 0 in compensation mode, enables all normal channels, fills IIO metadata, and registers the device. Raw reads temporarily adjust channel enable and battery mode where needed, read the 16-bit data register, apply battery gain if required, restore the control register, and return the value.

## Dependencies

The driver depends on platform MMIO resources, clock provider APIs, reset controls, regulators for optional `vref`, syscon/regmap for OTP trim values, IIO core, OF match data, polling helpers, and direct read/write MMIO accessors.

## Integration Points

OF compatibles select model data for AST2400, AST2500, AST2600 ADC0/ADC1, and AST2700 ADC0/ADC1. Device tree can provide `vref`, `aspeed,int-vref-microvolt`, and `aspeed,battery-sensing`. The driver registers derived clock dividers based on the parent clock from firmware. IIO exposes direct-mode voltage channels, sample-frequency writes, offset from compensation, scale from configured VREF, and debugfs register read access.

## Risks

The driver uses the first node named `syscon` to fetch trim data, which may be fragile on systems with multiple syscon nodes. Raw battery-channel reads temporarily rewrite engine control bits and depend on restoring the prior register value. Reference selection accepts only defined voltage ranges/values. Sampling-rate programming does not check `clk_set_rate()` return directly and relies on the resulting scaler rate. Compensation assumes channel 0 and a stable 1 ms settling delay.

## Test and Build Signals

Build should cover platform devices, IIO, clocks, resets, regulators, syscon, and OF matching. Runtime tests should verify probe on each compatible, fixed and regulator-backed VREF selection, sampling-rate bounds, raw reads on all channels, battery-sensing channel gain and offset, compensation value stability, trim data fallback, init-ready timeout behavior, power-down cleanup, and debugfs register reads. Failure signals include missing reset controller, unsupported VREF, trim/syscon access warnings, invalid sample rates, clock registration failures, and init polling timeout.
