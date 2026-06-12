# Research: sources/linux/drivers/iio/adc/ti_am335x_adc.c

## Purpose

This platform IIO driver supports the ADC portion of the TI AM335x/AM437x touchscreen ADC MFD. It configures sequencer steps for selected analog inputs, exposes direct and buffered voltage reads, shares the sequencer and IRQ with the touchscreen block, and optionally uses cyclic DMA from FIFO1.

## Important APIs/Data Structures

- `struct tiadc_device` stores the parent `ti_tscadc_dev`, DMA state, FIFO lock, channel mappings, step mappings, enabled-step masks, sample buffers, and per-channel delay/averaging settings.
- `struct tiadc_dma` holds DMA channel, coherent buffer, period sizing, FIFO threshold, and slave configuration.
- `tiadc_step_config()` programs sequencer step config and delay registers for all ADC channels.
- `tiadc_buffer_setup_ops` coordinates FIFO flush, step enable, DMA/IRQ setup, and teardown around buffer enable/disable.
- `tiadc_info` exposes direct raw and scale reads.

## Control Flow

Probe requires a device tree node, allocates the IIO device, obtains the parent MFD state, parses `ti,adc-channels` and optional per-channel average/open/sample delays, configures steps, initializes FIFO1 threshold and lock, allocates IIO channel specs, sets up a kfifo buffer plus shared threaded IRQ, registers the IIO device, and then tries to request an optional DMA channel. Direct raw reads reject access while buffered mode is active, wait for sequencer idle, flush FIFO1, enable the requested step once, poll FIFO1 until data appears or timeout, read all FIFO entries, keep the latest matching step ID, and notify the MFD that ADC conversion is done. Buffered enable reconfigures steps for continuous mode, enables active scan steps, starts DMA if present, caches step enables in the parent MFD, and enables FIFO overrun plus threshold IRQs when not using DMA. IRQ or DMA completion pushes FIFO samples to IIO buffers.

## Dependencies

The driver depends on the TI AM335x TSCADC MFD header and helper APIs, MMIO register access, platform devices, OF properties, IIO kfifo buffers, shared IRQs, DMAengine, coherent DMA allocation, mutexes, and PM sleep hooks.

## Integration Points

It binds to `ti,am3359-adc` and `ti,am4372-adc` platform devices created by the MFD. It shares FIFO/step resources with the touchscreen driver through `am335x_tsc_se_*()` helpers. Device tree controls channel selection and timing. DMA channel name `fifo1` is optional.

## Risks

ADC and touchscreen share hardware steps and IRQs, so step masks and FIFO handling must remain synchronized with the MFD. DMA is requested after IIO registration; failures other than `-ENODEV` unwind by unregistering IIO. FIFO overrun recovery disables and re-enables the ADC after waiting for the FSM, which is timing-sensitive. Direct reads poll with jiffies and can return `-EAGAIN` or `-EBUSY` when the requested step result is missing.

## Test/Build Signals

Build signals include platform, MFD, IIO kfifo, DMAengine, and PM APIs. Runtime signals include valid channel creation from `ti,adc-channels`, raw reads at 12-bit scale over 1.8 V, buffered capture with and without DMA, correct cleanup of DMA resources, FIFO overrun recovery, and suspend/resume restoring step configuration and cached buffered steps.

