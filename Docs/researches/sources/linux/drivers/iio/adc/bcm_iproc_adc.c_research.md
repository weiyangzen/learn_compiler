# Research: sources/linux/drivers/iio/adc/bcm_iproc_adc.c

## Purpose

This file implements the Broadcom iProc static ADC IIO driver. It exposes eight voltage ADC channels in direct mode, performs snapshot conversions through a syscon regmap shared with touchscreen hardware, and uses interrupts plus completions to return one raw sample at a time.

## Important APIs/Data Structures

`struct iproc_adc_priv` holds the syscon regmap, ADC clock, serialization mutex, IRQ number, active channel id, sampled channel value, and completion. The static `iproc_adc_iio_channels` table exposes `adc0` through `adc7`, each with raw readings and a shared voltage scale.

The driver registers `iproc_adc_read_raw` through `iproc_adc_iio_info`. Platform integration is via the OF compatible `brcm,iproc-static-adc`, the clock named `tsc_clk`, and the `adc-syscon` phandle.

## Control Flow

Probe allocates an IIO device, initializes the mutex and completion, resolves the syscon regmap, gets the ADC clock and IRQ, clears AUX scan mode, requests a shared threaded IRQ, enables the clock, powers/enables the ADC controller through `iproc_adc_enable`, sets IIO metadata, and registers the device.

`iproc_adc_do_read` serializes all conversions. It records the requested channel, clears pending interrupt state, configures the channel in snapshot mode, sets watermark 1, enables the channel watermark interrupt and top-level ADC interrupt bit, retries programming `IPROC_INTERRUPT_MASK` to work around rare write failures, then waits up to `IPROC_ADC_READ_TIMEOUT` for the interrupt handler to complete the conversion.

The threaded IRQ uses a top half (`iproc_adc_interrupt_handler`) and thread function (`iproc_adc_interrupt_thread`) with shared-IRQ filtering. When a channel watermark interrupt arrives, the handler checks valid FIFO entries, reads channel data, completes the wait, masks the channel watermark interrupt, clears channel status, and clears top-level interrupt status.

Scale reporting returns 1800 mV divided by `2^10`, matching 10-bit data. Remove unregisters the IIO device, disables the ADC controller, and disables the clock.

## Dependencies

The driver depends on platform/OF probing, syscon/regmap, an enabled clock named `tsc_clk`, shared IRQ handling, completions, MMIO register definitions encoded as offsets through regmap, and IIO core. It shares register space and interrupts with a touchscreen block.

## Integration Points

Device tree provides the syscon phandle and interrupt. The IIO device exposes direct raw and scale attributes for eight voltage channels. Because the IRQ is shared, the handler filters top-level ADC interrupt bits before claiming the interrupt.

## Risks

The code has a suspicious macro definition for `IPROC_ADC_CHANNEL_FULL_INTR_MASK` referencing `IPROC_ADC_IPROC_ADC_CHANNEL_FULL_INTR`, but that mask is not used in the file. The interrupt status clear path writes `intr_channels` rather than the full shifted mask, so changes around interrupt handling require careful hardware review.

The read path depends on a rare-write workaround for `IPROC_INTERRUPT_MASK`; failure leads to timeout and register dump. Because `chan_id` and `chan_val` are shared IRQ state, the mutex around reads is essential. Shared touchscreen hardware means enabling/disabling common control bits could conflict with another driver if ownership assumptions change.

## Test/Build Signals

Build coverage needs syscon, regmap, clocks, IRQ, and IIO. Runtime signals include successful `adc-syscon` lookup, clock enable, probe registration, raw reads for each channel, timeout behavior when IRQs are absent, and scale reporting as `1800 / 2^10`. Shared-IRQ testing should verify that unrelated touchscreen interrupts return `IRQ_NONE`.
