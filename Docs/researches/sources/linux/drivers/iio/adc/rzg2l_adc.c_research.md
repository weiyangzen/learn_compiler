# Research: sources/linux/drivers/iio/adc/rzg2l_adc.c

## Purpose

This file implements a Renesas RZ/G2L and RZ/G3S ADC IIO driver for direct software-triggered voltage and temperature conversions. It handles variant-specific channel counts, sampling timing, interrupt masks, reset controls, runtime PM, and system sleep restore.

## Important APIs and Data Structures

- `struct rzg2l_adc_hw_params` describes variant defaults for sampling period, interrupt mask, comparator timing, channel count, and whether `ADIVC` exists.
- `struct rzg2l_adc` stores MMIO base, resets, parsed channel data, completion, mutex, and last conversion values.
- `rzg2l_adc_conversion_setup()` configures software trigger mode, selected channel, sampling period, and conversion-end interrupts.
- `rzg2l_adc_isr()` stores completed channel results from `ADCR(n)` and completes the waiting reader.
- `rzg2l_adc_parse_properties()` uses IIO ADC helper channel allocation and annotates channels with voltage or temperature metadata.

## Control Flow

Probe selects hardware parameters from OF match data, parses firmware channel children, maps registers, deasserts `adrst-n` and `presetn`, enables runtime PM autosuspend, initializes ADC hardware, requests the IRQ, and registers a direct-mode IIO device. `read_raw()` locks the ADC, resumes runtime PM, configures a single channel, starts conversion, waits for the ISR completion with a short timeout, stops conversion, and returns the cached result. Runtime resume powers the ADC up; runtime suspend powers it down. System suspend forces runtime suspend and asserts resets; resume deasserts resets, force-resumes runtime PM, and reruns hardware initialization.

## Dependencies

The driver depends on platform MMIO resources, reset controls, runtime PM, IIO core, IIO ADC firmware helpers, completions, mutexes, interrupts, and polling helpers. It uses `device_get_match_data()` for SoC-specific register programming and `read_poll_timeout()` for reset/stop readiness.

## Integration Points

OF compatibles are `renesas,rzg2l-adc` and `renesas,r9a08g045-adc`. IIO exposes raw readings and labels derived from the static channel descriptor table. Firmware channel children select which channels become IIO channels. Reset names are `adrst-n` and `presetn`.

## Risks

Timeouts are very short, so clock, interrupt, or autosuspend issues can surface as direct-read failures. Channel count and interrupt mask differ between variants; mismatches in match data could mask valid interrupts or select nonexistent bits. A channel select error interrupt is acknowledged but not reported to the pending read beyond lack of completion. Resume must restore register defaults after resets or later conversions may use stale trigger/timing state.

## Test and Build Signals

Build requires platform device, reset, PM runtime, IIO, and IIO ADC helper support. Runtime validation should cover both compatible variants, all declared firmware channels, voltage and temperature labels, conversion timeout behavior with IRQ disabled/misrouted, autosuspend power transitions, reset assertion on sleep, and resume conversion after hardware reinitialization.
