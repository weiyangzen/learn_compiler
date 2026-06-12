# Research: sources/linux/drivers/iio/adc/imx8qxp-adc.c

## Purpose
This driver exposes the NXP i.MX8QXP ADC as an eight-channel IIO direct-mode voltage ADC. It supports raw conversions via software trigger, regulator-derived scale, sample-frequency reporting, debugfs register reads, IRQ completion, and runtime PM autosuspend.

## Important APIs and Data Structures
`struct imx8qxp_adc` stores device, MMIO registers, peripheral and IPG clocks, `vref` regulator, read mutex, conversion completion, and a FIFO cache. `imx8qxp_adc_iio_channels` defines eight voltage channels. Helpers configure ADC control, command, trigger, FIFO watermark, reset, and disable registers using `FIELD_PREP()` and `FIELD_GET()`.

## Control Flow
Probe maps registers, acquires IRQ, `per` and `ipg` clocks, and `vref`, enables power and clocks, requests IRQ, resets the ADC, registers IIO, and enables runtime PM autosuspend. Raw reads resume the device, lock, program the selected channel command, configure FIFO watermark IRQ, enable ADC, start software trigger, wait for completion, then return the first FIFO sample. The ISR reads FIFO count, drains available samples from `RESFIFO`, and completes the waiting read.

## Dependencies
The file depends on platform resources, runtime PM, two clocks, regulator, interrupt/completion primitives, IIO direct mode, bitfield helpers, and MMIO accessors.

## Integration Points
OF compatible is `nxp,imx8qxp-adc`; driver name is `imx8qxp-adc`. Debugfs register access reads aligned registers up to the test register while holding runtime PM. Runtime suspend disables ADC, clocks, and regulator; resume reverses that and resets the ADC.

## Risks
`pm_runtime_get_sync()` return values are not checked before register access. Read cleanup calls `pm_runtime_put_sync_autosuspend()` before timeout handling but after starting conversion; incorrect runtime PM state could make conversions fail. FIFO array capacity is 16, so unexpected FIFO count above the hardware max would be dangerous, though the field mask is five bits.

## Test and Build Signals
Build requires PM runtime, IIO, clock, regulator, platform, IRQ, and bitfield APIs. Runtime tests should verify probe, raw reads on all channels, autosuspend/resume cycles, scale and sample-frequency reads, and absence of conversion timeouts under repeated reads.
