# Research: sources/linux/drivers/iio/adc/at91-sama5d2_adc.c

## Purpose

This file implements the IIO ADC driver for Atmel/Microchip SAMA5D2-compatible ADC blocks, including SAMA5D2 and SAMA7G5 variants. It exposes voltage, differential voltage, touchscreen position/pressure, and SAMA7G5 temperature readings through IIO direct mode and software-buffered triggered capture. The driver also handles hardware trigger selection, oversampling configuration, optional DMA-backed hardware FIFO operation, regulator/clock/runtime-PM sequencing, and NVMEM-backed temperature calibration.

## Important APIs/Data Structures

Key exported kernel integration points are the `platform_driver` named `at91-sama5d2_adc`, the `of_device_id` table for `atmel,sama5d2-adc` and `microchip,sama7g5-adc`, and the `iio_info` callbacks `at91_adc_read_raw`, `at91_adc_write_raw`, `at91_adc_read_avail`, `at91_adc_update_scan_mode`, `at91_adc_fwnode_xlate`, and `at91_adc_set_watermark`.

The main state object is `struct at91_adc_state`, which stores the MMIO base, IRQ, peripheral clock, analog and reference regulators, selected trigger, current channel, waitqueue state for single conversions, oversampling ratio, SoC-specific layout, DMA state, touchscreen state, temperature state, and a reusable IIO buffer. `struct at91_adc_platform` describes register layout, channel tables, channel counts, touchscreen channel indexes, hardware trigger count, oversampling values, and temperature capability. `struct at91_adc_reg_layout` abstracts register offsets for SAMA5D2 and SAMA7G5, including SAMA7G5's separate EOC interrupt registers.

The driver defines channel tables for SAMA5D2 and SAMA7G5 via `AT91_SAMA*_CHAN_SINGLE`, `AT91_SAMA*_CHAN_DIFF`, `AT91_SAMA5D2_CHAN_TOUCH`, `AT91_SAMA5D2_CHAN_PRESSURE`, and `AT91_SAMA5D2_CHAN_TEMP`. DMA state is kept in `struct at91_adc_dma`, touchscreen state in `struct at91_adc_touch`, and temperature calibration in `struct at91_adc_temp_sensor_clb`.

## Control Flow

Probe allocates an IIO device, selects the platform data from the compatible string, optionally reads SAMA7G5 temperature calibration from the `temperature_calib` NVMEM cell, reads `atmel,min-sample-rate-hz`, `atmel,max-sample-rate-hz`, `atmel,startup-time-ms`, and optional `atmel,trigger-edge-type`, maps registers, requests the ADC IRQ, enables `vddana` and `vref`, enables `adc_clk`, initializes runtime PM, resets/configures ADC hardware, sets the initial sample rate and oversampling, initializes buffers/triggers, then registers the IIO device.

Single direct reads claim direct mode, lock `st->lock`, runtime-resume the device, configure differential/single-ended channel mode through `COR`, enable the channel and EOC interrupt, start conversion, wait up to 1000 ms for `at91_adc_interrupt` to fill `conversion_value`, adjust the value for the current oversampling ratio, sign-extend differential channels, disable interrupts/channel, acknowledge `LCDR`, and release runtime PM. Temperature processed reads temporarily reconfigure the ADC for 10 MHz, oversampling 256, special track timing, read bandgap and temperature source values, restore the previous sample/oversampling configuration, then apply NVMEM calibration.

Buffered capture has two paths. Without DMA, the trigger handler waits for all active EOC bits, reads each active voltage channel, oversampling-adjusts values, and pushes a timestamped buffer. With DMA, `at91_adc_set_watermark` initializes a cyclic DMA transfer when a hardware trigger and watermark greater than one are requested; the DMA callback polls the IIO trigger, and `at91_adc_trigger_handler_dma` computes completed bytes, adjusts samples, timestamps batches, and pushes them into IIO buffers.

Touchscreen capture is treated as a special scan mask. Buffer prepare for touch enables touchscreen mode, pen detection, and periodic trigger setup. IRQ paths switch between pen, no-pen, and data-ready states, compute X/Y/pressure, and defer buffer pushing through `touch_st.workq`.

## Dependencies

The driver depends on platform device probing, OF/device properties, MMIO access, interrupts, clocks, regulators, DMA engine, NVMEM consumer support, runtime PM, pinctrl sleep/default states, and IIO triggered buffer infrastructure. It consumes SoC-specific register definitions from `dt-bindings/iio/adc/at91-sama5d2_adc.h`.

It requires the hardware resources `adc_clk`, `vddana`, `vref`, one IRQ, an MMIO region, and optionally an `rx` DMA channel and `temperature_calib` NVMEM cell. The reference voltage is obtained from the regulator and is used for scale reporting.

## Integration Points

Userspace sees IIO channels for raw voltage, differential voltage, touchscreen position/pressure on SAMA5D2, and processed temperature on calibrated SAMA7G5 devices. Device tree selects the SoC layout and supplies sample-rate bounds, startup timing, and trigger edge type. Hardware-triggered buffers expose optional FIFO attributes when using a hardware trigger. The `fwnode_xlate` callback maps firmware channel indexes to IIO channel indexes for consumers.

The driver integrates with runtime PM for direct reads and buffers, with DMA for high-watermark hardware-triggered capture, and with system suspend/resume to reset the ADC before suspend and restore buffer/trigger state on resume.

## Risks

The code has many stateful transitions across runtime PM, direct reads, triggered buffers, DMA, and touchscreen mode. Mixed scan masks containing both touchscreen and regular channels are rejected; future channel table changes must preserve that separation. DMA timestamping divides elapsed time by `sample_count`, so unexpected zero transferred samples would be risky if DMA status accounting changes. Temperature reads temporarily rewrite sample-rate and oversampling state and rely on restore sequencing after failures.

SAMA7G5 has separate EOC interrupt registers and an errata comment that avoids writes to `EOC_IDR`; changes to interrupt helper logic may break one SoC while appearing correct on the other. The temperature channel is dropped if calibration init fails, so userspace-visible channel counts depend on NVMEM availability.

## Test/Build Signals

Build coverage should include `CONFIG_AT91_SAMA5D2_ADC`, IIO buffer support, regulator, runtime PM, DMA, and NVMEM configurations. Useful runtime signals are successful probe logs showing the selected trigger and ADC version, valid raw reads, scale reads based on `vref`, accepted/rejected oversampling values from `read_avail`, buffer capture with watermark 1 and with DMA watermarks greater than 1, and suspend/resume with buffers enabled. Device-tree validation should cover required rate/startup properties, optional trigger edge selection, and optional `temperature_calib` behavior.
