# Research: sources/linux/drivers/iio/adc/npcm_adc.c

## Purpose

This file implements the Nuvoton NPCM SoC ADC IIO driver for NPCM7xx and NPCM8xx variants. It exposes eight voltage channels with raw readings, scale based on external or internal reference voltage, and sampling frequency derived from the ADC clock divider.

## Important APIs/Data Structures

- `struct npcm_adc_info` contains variant resolution, data mask, and internal reference voltage.
- `struct npcm_adc` stores MMIO base, clock, waitqueue, optional reference regulator, reset control, lock, interrupt status, and variant data.
- `npcm_adc_iio_channels[]` defines eight voltage channels.
- `npcm_adc_isr()` acknowledges conversion interrupts and wakes waiters.
- `npcm_adc_read()` selects a channel, starts conversion, waits for interrupt completion, and reads masked data.
- `npcm_adc_read_raw()` exposes raw, scale, and sample frequency.

## Control Flow

Probe allocates the IIO device, reads match data, maps registers, gets reset and clock handles, calculates `adc_sample_hz` from the current divider register and clock rate, requests the ADC IRQ, selects external reference if the optional `vref` regulator exists or internal reference otherwise, initializes the waitqueue, enables ADC/interrupt bits, starts conversion, and registers the IIO device. A raw read locks the device, updates `ADCCON` with the channel and conversion bit, waits up to 10 ms for `int_status`, resets the ADC module if conversion remains stuck, then reads `ADCDATA` and masks it by variant resolution.

## Dependencies

- Platform MMIO resource and IRQ.
- Clock framework for ADC clock rate.
- Reset controller.
- Optional `vref` regulator.
- IIO direct-mode core.
- OF compatibles `nuvoton,npcm750-adc` and `nuvoton,npcm845-adc`.

## Integration Points

The driver integrates directly with NPCM SoC hardware registers. Variant match data chooses 10-bit/2048 mV internal-reference behavior for NPCM7xx or 12-bit/1229 mV behavior for NPCM8xx. If an external regulator is present, scale uses `regulator_get_voltage()` and clears `REFSEL`; otherwise it sets `REFSEL` for internal reference.

## Risks

- Probe calls `clk_disable_unprepare()` on error/remove but never explicitly enables the clock in the visible probe path, relying on existing clock state or missing a prepare/enable step.
- Conversion timeout reset asserts/deasserts the reset line and restarts conversion while returning `-ETIMEDOUT`; callers must retry.
- `int_status` is set after wakeup in the ISR, which can be sensitive to waitqueue ordering.
- Optional regulator errors other than `-ENODEV` are fatal, while missing regulator silently uses internal reference.

## Test/Build Signals

Build with platform, reset, regulator, clock, MMIO, IRQ, and IIO support. Runtime checks should confirm probe on both compatibles, raw reads on all eight channels, scale with and without `vref`, sample-frequency calculation from divider bits, interrupt wakeup behavior, timeout reset behavior, and remove cleanup of ADC enable, regulator, and clock state.
