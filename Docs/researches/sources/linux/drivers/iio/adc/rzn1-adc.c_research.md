# Research: sources/linux/drivers/iio/adc/rzn1-adc.c

## Purpose

This file implements the Renesas RZ/N1 ADC IIO driver. The controller can expose ADC1, ADC2, or both, based on optional regulator descriptions for each ADC core, and provides direct 12-bit voltage readings plus per-core scale values.

## Important APIs and Data Structures

- Static channel tables `rzn1_adc1_channels`, `rzn1_adc2_channels`, and `rzn1_adc1_adc2_channels` represent ADC1-only, ADC2-only, and dual-core exposure.
- `struct rzn1_adc` stores MMIO registers, mutex, and VREF values; negative VREF values indicate that the corresponding ADC core is unused.
- `rzn1_adc_core_get_regulators()` detects core availability by optional `avdd` and `vref` regulators and stores VREF in millivolts.
- `rzn1_adc_vc_*()` helpers configure, start, stop, and poll virtual-channel conversions.
- `rzn1_adc_read_raw_ch()` maps IIO channels 0-7 to ADC1 and 8-15 to ADC2.

## Control Flow

Probe allocates the IIO device, maps registers, enables `pclk` and `adc` clocks, checks optional regulator pairs for ADC1 and ADC2, selects the correct channel table, enables runtime PM autosuspend, and registers the direct-mode device. A raw read acquires runtime PM, locks the ADC, configures the selected virtual channel for ADC1 or ADC2, sets the force bit, polls until hardware clears it, reads the corresponding data register, and returns the raw sample. Scale reads return the VREF for the core that owns the requested channel divided by 2^12. Runtime suspend powers the ADC down; runtime resume powers it up and waits for `ADC_BUSY` to clear.

## Dependencies

The driver depends on platform MMIO, two clocks named `pclk` and `adc`, optional regulator consumers, runtime PM, IIO core, mutexes, bitfield helpers, and atomic polling helpers. It does not use an IRQ path.

## Integration Points

The OF compatible is `renesas,rzn1-adc`. Optional supply names are `adc1-avdd`, `adc1-vref`, `adc2-avdd`, and `adc2-vref`; complete AVDD/VREF pairs determine exposed channel groups. IIO direct reads expose raw and scale attributes, with scale shared by type for single-core mode and per-channel for dual-core mode.

## Risks

Partial regulator descriptions silently disable a core when one regulator is absent, which can surprise board integrations. The polling wait is based on an estimated worst-case conversion time and uses atomic polling. The function doing the low-level read returns zero after storing the result, relying on the caller to convert success into `IIO_VAL_INT`; changes there could easily break read semantics. Shared VC state is protected by a mutex, but no IRQ/event buffering exists.

## Test and Build Signals

Build with clocks, regulators, PM runtime, and IIO. Runtime tests should cover ADC1-only, ADC2-only, dual-core, and no-core regulator configurations; raw reads across both channel ranges; scale values from regulator voltage; busy/timeout paths; autosuspend power-down/up; and invalid channel rejection.
