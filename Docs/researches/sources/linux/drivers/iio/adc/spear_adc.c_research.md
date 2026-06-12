# Research: sources/linux/drivers/iio/adc/spear_adc.c

## Purpose

This file implements the ST SPEAr ADC IIO driver. It exposes eight direct voltage channels, IRQ-driven raw reads, a configurable ADC sampling clock, optional averaging and external reference properties, and register-layout handling for SPEAr600 versus SPEAr3xx-style mappings.

## Important APIs and Data Structures

- `struct spear_adc_state` stores device, two register-layout views, clock, completion, mutex, current clock, sampling frequency, averaging, external VREF, and last value.
- `struct adc_regs_spear3xx` and `struct adc_regs_spear6xx` describe the variant register layouts.
- `spear_adc_set_clk()`, `spear_adc_set_status()`, `spear_adc_set_ctrl()`, and `spear_adc_set_scanrate()` abstract register programming.
- `spear_adc_read_raw()` starts a conversion and waits for ISR completion.
- `spear_adc_write_raw()` updates `IIO_CHAN_INFO_SAMP_FREQ`.

## Control Flow

Probe maps the ADC registers, aliases the SPEAr3xx and SPEAr600 views, enables the clock, requests the IRQ, reads required `sampling-frequency` and optional `average-samples` and `vref-external` properties, configures hardware, initializes completion, and registers the direct-mode IIO device. A raw read locks the ADC, builds the status word with channel, averaging, start, enable, and internal/external VREF selection, writes it, waits indefinitely for ISR completion, returns the value latched by the ISR, and unlocks. The ISR reads the average/data register, which also clears the IRQ, stores the result, and completes the read.

## Dependencies

The driver depends on platform MMIO, clocks, interrupts, completions, mutexes, firmware properties, and IIO sysfs support. It uses raw MMIO accessors and `device_is_compatible()` to choose SPEAr600-specific register offsets.

## Integration Points

The OF compatible is `st,spear600-adc`. Device tree must provide `sampling-frequency`; `average-samples` and `vref-external` are optional. IIO exposes raw, scale, and sampling-frequency attributes for eight channels, and the sampling frequency is writable within the configured min/max range.

## Risks

Raw reads wait without a timeout, so a missing interrupt can block userspace. Scale returns `vref_external`, which defaults to zero when the internal reference is selected, making scale semantics dependent on board property usage. Clock divider calculation rounds from APB rate and may not produce the requested frequency exactly. Register layout abstraction is partial and still writes some SPEAr600-view registers unconditionally.

## Test and Build Signals

Build with platform, clock, IRQ, and IIO support. Runtime checks should cover required property validation, frequency bounds and rounding, raw reads on all channels, IRQ completion, averaging property effects, internal versus external reference selection, and behavior when the IRQ does not fire.
