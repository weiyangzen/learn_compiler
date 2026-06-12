# Research: sources/linux/drivers/iio/adc/gehc-pmc-adc.c

## Purpose
This I2C driver supports the GE HealthCare PMC ADC, a 16-channel voltage and 16-channel current monitor. It exposes processed readings directly in millivolts or milliamps through IIO.

## Important APIs and Data Structures
`struct pmc_adc` only stores the `i2c_client`. `pmc_adc_channels` declares 32 channels: 16 `IIO_VOLTAGE` entries and 16 `IIO_CURRENT` entries. Channel addresses encode protocol commands using `PMC_ADC_CMD_READ_VOLTAGE()` and `PMC_ADC_CMD_READ_CURRENT()`. `pmc_adc_info` provides `read_raw` and firmware-node translation.

## Control Flow
Probe enables four regulators in bulk, enables an optional oscillator clock, allocates the IIO device, reads the protocol version command, rejects unsupported versions, and registers the device. Processed reads call `pmc_adc_read_raw_ch()`, which performs an SMBus swapped-word read and sign-extends the 16-bit returned value. `pmc_adc_fwnode_xlate()` maps firmware references with two arguments: acquisition type and channel number.

## Dependencies
The driver depends on I2C SMBus word and byte transactions, bulk regulator enablement for `vdd`, `vdda`, `vddio`, and `vref`, an optional `osc` clock, IIO core, and the GEHC PMC ADC dt-bindings constants.

## Integration Points
The OF compatible is `gehc,pmc-adc`; the I2C device ID is `pmc-adc`. Firmware consumers can reference voltage or current channels through `GEHC_PMC_ADC_VOLTAGE` or `GEHC_PMC_ADC_CURRENT` plus the channel index.

## Risks
The driver assumes protocol version `0x01`; any firmware or device revision mismatch prevents probe. It trusts device-side scaling and reports values as processed, so raw ADC code and scale are not exposed. Reads are not explicitly mutex-protected, relying on simple independent I2C commands.

## Test and Build Signals
Build requires I2C, IIO, regulator, clock, and GEHC dt-bindings headers. Runtime signals are successful regulator/clock enablement, protocol version read returning `0x01`, valid fwnode translation for both acquisition types, and signed processed values returned through `IIO_CHAN_INFO_PROCESSED`.
