# Research: sources/linux/drivers/iio/adc/sophgo-cv1800b-adc.c

## Purpose

This file implements a Sophgo CV1800B SARADC IIO driver. It exposes three direct voltage channels, fixed 12-bit scale, computed sampling frequency, and can wait for conversion completion by optional IRQ or by polling busy status.

## Important APIs and Data Structures

- `struct cv1800b_adc` stores completion, MMIO registers, mutex, clock, and optional IRQ number.
- `sophgo_channels` defines three voltage channels with raw, shared scale, and shared sampling-frequency attributes.
- `cv1800b_adc_start_measurement()` selects a channel and enables conversion.
- `cv1800b_adc_wait()` chooses IRQ completion or `readl_poll_timeout()` depending on IRQ availability.
- `cv1800b_adc_interrupt_handler()` acknowledges the ADC interrupt and completes the pending read.

## Control Flow

Probe allocates the IIO device, enables the input clock, maps registers, optionally requests an IRQ and enables ADC interrupts, initializes a mutex, programs default timing fields in `CYC_SET`, and registers the direct-mode IIO device. Raw reads lock the ADC, start a conversion for the channel scan index, wait for completion, read the channel result register, unlock, verify the valid bit, and return the 12-bit result. Scale reads return 3300 mV over 12 bits. Sampling-frequency reads derive the effective rate from the clock divider and configured startup, sample, and compare cycle fields.

## Dependencies

The driver depends on platform MMIO, clocks, optional interrupts, completions, mutexes, IIO core, bitfield helpers, and polling helpers. It does not use runtime PM or regulators.

## Integration Points

The OF compatible is `sophgo,cv1800b-saradc`. The clock is unnamed and mandatory. IRQ is optional: if absent or unavailable, polling mode is used. IIO exposes direct raw reads, scale, and sample frequency for three voltage channels.

## Risks

The driver assumes a 3.3 V reference and does not model regulator variation. Optional IRQ handling uses `platform_get_irq_optional()` and treats negative values as polling mode, so firmware/IRQ mistakes may degrade to polling. Raw reads can return `-ENODATA` if the valid bit is not set after completion. Timing configuration is fixed at probe and there is no write path to adjust it.

## Test and Build Signals

Build with clock, platform, interrupt, and IIO support. Runtime tests should cover IRQ and polling modes, all three channel reads, timeout when busy never clears, invalid result bit handling, sample-frequency calculation from clock rate and timing register fields, and probe failure for missing clock or MMIO resource.
