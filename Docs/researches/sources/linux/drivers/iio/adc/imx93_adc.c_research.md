# Research: sources/linux/drivers/iio/adc/imx93_adc.c

## Purpose
This platform driver supports the NXP i.MX93 ADC as an eight-channel IIO direct-mode voltage ADC. It handles calibration, one-shot normal conversions, regulator-derived scale, sample-frequency reporting, IRQ completion, and runtime PM.

## Important APIs and Data Structures
`struct imx93_adc` stores device, MMIO registers, IPG clock, conversion IRQ, `vref` regulator, mutex, and completion. `imx93_adc_iio_channels` declares eight voltage channels. Helper functions manage power state, ADC clock selection, calibration, one-shot conversion setup, and interrupt acknowledgement.

## Control Flow
Probe maps registers, obtains the third IRQ for conversion, gets the IPG clock and reference regulator, enables both, requests IRQ, runs calibration, configures the ADC clock, registers IIO, and enables autosuspend runtime PM. Raw reads resume the device, lock, configure the channel mask and interrupt mask, select one-shot mode, start conversion, wait for completion, read the channel result register, unlock, and autosuspend. The ISR acknowledges end-of-chain/end-of-conversion bits, completes reads, and reports unexpected interrupt bits.

## Dependencies
The code depends on platform MMIO and IRQ resources, runtime PM, `readl_poll_timeout()`, clock, regulator, completions, mutexes, and IIO core.

## Integration Points
OF compatible is `nxp,imx93-adc`; driver name is `imx93-adc`. The driver expects conversion IRQ at index 2. Runtime suspend powers down the ADC and disables clock/regulator; resume powers the ADC up after enabling them.

## Risks
Calibration can take up to two minutes and only warns on calibration failure after completion, so inaccurate results can still be exposed. `pm_runtime_get_sync()` return values are not checked. IRQ index assumptions must match platform descriptions. Runtime resume powers up but does not rerun calibration.

## Test and Build Signals
Build requires IIO, PM runtime, platform, clock, regulator, IRQ, and iopoll APIs. Runtime validation should check calibration path, raw reads on all eight channels, IRQ acknowledgment, scale and sampling frequency, and suspend/resume behavior without unexpected interrupt errors.
