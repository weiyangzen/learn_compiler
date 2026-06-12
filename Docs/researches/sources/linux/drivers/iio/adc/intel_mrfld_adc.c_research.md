# Research: sources/linux/drivers/iio/adc/intel_mrfld_adc.c

## Purpose
This platform driver supports the Basin Cove PMIC ADC used on Intel Merrifield platforms. It exposes voltage, resistance, current, and temperature channels through IIO direct reads.

## Important APIs and Data Structures
`struct mrfld_adc` stores the PMIC regmap, conversion completion, and a mutex protecting IPC/regmap conversion sequences. `mrfld_adc_requests` maps IIO channel numbers to Basin Cove ADC IRQ request bits. `mrfld_adc_channels` defines nine raw channels, and `iio_maps` links them to battery and temperature consumers.

## Control Flow
Probe allocates the IIO device, initializes mutex and completion, gets the parent PMIC regmap, requests a shared threaded IRQ, registers IIO maps, and registers IIO. A raw read locks the ADC and calls `mrfld_adc_single_conv()`. That routine clears interrupt masks, waits for `BCOVE_GPADCREQ_BUSY` to clear, writes request plus IRQ enable, waits up to one second for ISR completion, reads the channel's big-endian result register, and restores interrupt masks.

## Dependencies
The driver depends on Intel SoC PMIC and Merrifield MFD definitions, regmap polling and bulk read, completions, platform IRQ, IIO maps, and unaligned/big-endian helpers.

## Integration Points
Platform ID and driver name are `mrfld_bcove_adc`. IIO consumer maps expose battery voltage/current/resistance and PMIC/system/battery temperature channels to `bcove-battery` and `bcove-temp`.

## Risks
The conversion sequence manipulates shared PMIC interrupt masks and must restore them in all paths. Request mapping uses channel indices directly, so channel-table order and request-table order must stay aligned. A busy GPADC or missing IRQ returns timeout.

## Test and Build Signals
Build requires Intel PMIC MFD headers, IIO, regmap, completions, and platform IRQ support. Runtime checks include successful shared IRQ registration, raw reads on all mapped channels, timeout behavior when hardware is busy, and restored PMIC interrupt masks after failures.
