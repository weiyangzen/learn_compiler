# Research: sources/linux/drivers/iio/adc/intel_dc_ti_adc.c

## Purpose
This platform driver exposes the Intel Dollar Cove TI PMIC GPADC through IIO. It provides four channels for battery voltage and temperature-related PMIC measurements, with calibrated processed voltage reporting for VBAT.

## Important APIs and Data Structures
`struct dc_ti_adc_info` stores a conversion mutex, wait queue, device, PMIC regmap, VBAT zero-scale and gain-error calibration, and a conversion-done flag. `dc_ti_adc_channels` defines one voltage channel and three temperature channels. IIO maps connect channels to `chtdc_ti_battery` consumers.

## Control Flow
Probe obtains the PMIC regmap from the parent `intel_soc_pmic`, reads VBAT calibration from `DC_TI_VBAT_ZSE_GE_REG`, registers consumer maps, requests a threaded IRQ, and registers IIO. Raw reads lock the ADC, optionally enable BPTHERM bias and wait 35 ms for the battery-temperature channel, run `dc_ti_adc_sample()`, then return raw or processed data. Sampling enables the ADC, selects the channel, waits the required 25 microseconds before start, waits up to five seconds for the ISR to wake the wait queue, reads the 10-bit result, and disables ADC/start bits.

## Dependencies
The file depends on the Intel SoC PMIC MFD regmap, platform IRQ, wait queues, mutex cleanup helpers, IIO maps, and bitfield helpers.

## Integration Points
Platform ID is `chtdc_ti_adc`; driver name is `dc_ti_adc`. Consumer maps expose channel names to the Dollar Cove battery driver. The ISR is threaded and wakes blocking conversions.

## Risks
Conversion timeout is long by design at five seconds. BPTHERM bias must be cleared after battery-temperature reads; errors before clearing are handled by post-sample cleanup. VBAT processed values depend on signed calibration nibbles and fixed scale arithmetic. The ADC enable and start writes must remain separated by the documented delay.

## Test and Build Signals
Build requires Intel PMIC MFD headers, regmap, wait queues, IIO, and platform IRQ support. Runtime checks include calibration decoding, raw reads on all channels, processed VBAT conversion, BPTHERM bias behavior, and IRQ wakeups without timeout.
