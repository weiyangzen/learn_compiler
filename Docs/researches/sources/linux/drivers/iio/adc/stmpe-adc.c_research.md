# Research: sources/linux/drivers/iio/adc/stmpe-adc.c

## Purpose
This file implements the IIO ADC driver for STMPE811/STMPE family MFD devices. It exposes voltage channels and a processed temperature channel, drives ADC and temperature conversions through STMPE registers, and uses MFD-provided interrupts to complete synchronous reads.

## Important APIs/Data Structures
- `struct stmpe_adc` stores the parent `struct stmpe`, lock, dynamically populated channel specs, completion, requested channel, and latest conversion value.
- `stmpe_read_voltage()` starts one ADC capture by writing `STMPE_REG_ADC_CAPT` and waits for a per-channel ADC interrupt.
- `stmpe_read_temp()` starts one temperature conversion with `STMPE_START_ONE_TEMP_CONV`, waits for completion, and converts the raw value to millidegrees C.
- `stmpe_adc_isr()` handles both ADC and temperature IRQs, reads the appropriate data register, clears ADC interrupt status when needed, and completes waiters.
- `stmpe_adc_init_hw()` enables the STMPE ADC block and runs common STMPE811 ADC initialization.

## Control Flow
Probe requests the ADC IRQ and optional temperature IRQ, gets the parent STMPE state, reads `st,norequest-mask`, creates voltage channel specs for clear bits, appends one temperature channel, initializes hardware, enables ADC interrupts for allowed channels, clears pending status, and registers the IIO device.

`read_raw` dispatches voltage raw reads to `stmpe_read_voltage()` and temperature processed reads to `stmpe_read_temp()`. Both paths serialize with `info->lock`, reinitialize the completion, set the requested channel, trigger hardware, wait up to one second, and return either the ISR-filled value or a timeout.

## Dependencies
- Depends on the parent STMPE MFD API: `stmpe_enable()`, `stmpe_disable()`, `stmpe_reg_read/write()`, `stmpe_block_read()`, and `stmpe811_adc_common_init()`.
- Uses platform named IRQs `STMPE_ADC` and optionally `STMPE_TEMP_SENS`, OF property parsing, IIO direct mode, completions, and threaded IRQs.

## Integration Points
- The device is a platform child under an STMPE MFD parent and obtains parent state through `dev_get_drvdata(pdev->dev.parent)`.
- The `st,norequest-mask` property removes voltage channels from the IIO channel list and from enabled ADC interrupts.
- Resume re-runs hardware init to restore ADC block programming after sleep.

## Risks
- Temperature channel creation uses the loop index after `for_each_clear_bit()`; with all voltage bits masked, the temperature channel index still depends on the macro behavior and should be validated.
- The ADC ISR returns `IRQ_NONE` for unrelated channel status, so shared interrupt behavior depends on the MFD IRQ routing.
- Conversion timeout cleanup clears ADC status only for voltage reads; temperature timeout has no equivalent register clear in this file.
- Scale is hardcoded to 3300 mV and resolution follows `stmpe->mod_12b`, so board-specific reference differences are not represented here.

## Test/Build Signals
- Build with STMPE MFD and IIO enabled.
- Runtime tests should cover voltage reads, temperature reads, masked channels, optional absence of the temperature IRQ, timeout behavior, and resume followed by a conversion.
