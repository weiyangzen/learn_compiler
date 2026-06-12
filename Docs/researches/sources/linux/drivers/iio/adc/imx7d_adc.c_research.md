# Research: sources/linux/drivers/iio/adc/imx7d_adc.c

## Purpose
This platform driver supports the Freescale/NXP i.MX7D ADC as a 16-channel IIO voltage device. It provides raw reads, regulator-derived scale, sample-frequency reporting, interrupt-driven conversion completion, and system sleep PM.

## Important APIs and Data Structures
`struct imx7d_adc` contains device, MMIO, clock, mutex, regulator, cached value/channel, prescaler, feature configuration, and completion. `struct imx7d_adc_feature` stores clock predivider, averaging selection, and core timing. `imx7d_adc_iio_channels` defines 16 voltage channels, though hardware conversion results are selected through four logical channels.

## Control Flow
Probe maps registers, gets IRQ, clock, and `vref`, initializes completion and feature defaults, requests the IRQ, enables regulator and clock, initializes hardware, installs cleanup, and registers IIO. Raw reads lock the device, reinitialize completion, fold the requested channel to the low two bits, program channel configuration and averaging, then wait for the conversion interrupt. The ISR checks channel-complete status, reads the appropriate shared result register, completes the waiter, and clears completion or timeout status bits.

## Dependencies
The driver depends on platform MMIO/IRQ resources, a named `adc` clock, a `vref` regulator, IIO core, mutexes, completions, and sleep PM helpers.

## Integration Points
OF compatible is `fsl,imx7d-adc`; driver name is `imx7d_adc`. Debugfs register access supports aligned reads up to `IMX7D_REG_ADC_ADC_CFG`. PM callbacks call the same enable/disable routines used during probe cleanup.

## Risks
Only four logical conversion channels are used in `imx7d_adc_read_raw()` via `chan->channel & 0x03`, so the 16 exposed channels map through repeated logical slots. Register status clearing writes modified status values and depends on hardware semantics. Sample frequency is computed from hardcoded 24 MHz input and selected predivider rather than querying the actual clock rate.

## Test and Build Signals
Build requires IIO, regulator, clock, platform, interrupt, and PM APIs. Runtime signals include successful regulator and clock enable, IRQ completion for raw reads, sensible scale from `vref`, sample frequency reporting, and no conversion-timeout interrupt errors.
