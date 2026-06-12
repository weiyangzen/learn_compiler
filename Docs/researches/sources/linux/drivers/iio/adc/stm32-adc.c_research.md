# Research: sources/linux/drivers/iio/adc/stm32-adc.c

## Purpose

This file implements the STM32 per-ADC IIO driver. It exposes direct raw/processed reads, hardware-triggered buffered capture, optional DMA, external trigger selection and polarity, oversampling, channel parsing, internal channels, calibration, runtime PM, and suspend/resume for STM32F4, STM32H7, STM32MP1, and STM32MP13 ADC instances.

## Important APIs and Data Structures

- `struct stm32_adc_cfg` is the per-compatible behavior table: register spec, channel limits, trigger list, feature flags, prepare/start/stop/unprepare callbacks, IRQ clear, oversampling setup, sampling cycles, and internal-channel timing.
- `struct stm32_adc` stores the common parent data, instance offset, completion, IRQ, scan buffer, DMA channel/buffer, resolution, trigger polarity, differential/preselection masks, sample-time registers, calibration state, internal channel mapping, and oversampling index.
- `struct stm32_adc_regspec` and `struct stm32_adc_regs` describe all per-variant register fields used by generic code.
- `stm32_adc_single_conv()` implements direct single-channel conversion.
- `stm32_adc_buffer_postenable()` and `stm32_adc_buffer_predisable()` manage triggered buffered capture.

## Control Flow

Probe retrieves the parent `stm32_adc_common`, reads the instance `reg` offset, requests the child IRQ, gets the optional instance clock, parses assigned resolution, requests optional DMA, parses channel firmware in generic child-node form or legacy properties, sets up the triggered buffer, enables runtime PM, starts hardware, registers the IIO device, and creates debugfs calibration entries when enabled. Direct reads claim direct mode, resume PM, program one channel in the sequence, force software trigger, enable EOC IRQ, start conversion, wait for completion, stop conversion, disable IRQ, and autosuspend. Buffered capture resumes PM, programs the selected trigger, starts DMA when available, enables overrun and possibly EOC IRQs, starts conversions, and pushes data from either DMA callbacks or trigger-handler/IRQ buffering. Suspend stops active buffers and force-suspends; resume restarts active buffers after restoring scan mode.

## Dependencies

The driver depends on the STM32 ADC core parent, IIO core, IIO triggered buffers, IIO timer and LPTIM trigger helpers, IRQs, completions, clocks, runtime PM, DMAEngine, coherent DMA memory, NVMEM for VREFINT calibration, debugfs, firmware properties, and register definitions from `stm32-adc-core.h`.

## Integration Points

OF compatibles are `st,stm32f4-adc`, `st,stm32h7-adc`, `st,stm32mp1-adc`, and `st,stm32mp13-adc`. The parent core supplies shared base, physical base, VREF, rate, and logical IRQ mapping. Firmware channels can be described as child nodes with `reg`, optional `label`, optional `diff-channels`, and optional `st,min-sample-time-ns`, or through legacy `st,adc-channels`, `st,adc-diff-channels`, and `st,min-sample-time-nsecs`. Hardware triggers are validated against STM32 timer/LPTIM trigger names. Optional `rx` DMA enables cyclic DMA buffering; without DMA the driver uses IRQ-triggered PIO buffering with timestamps.

## Risks

The driver spans several register layouts, so compatible tables must precisely match masks, sampling cycles, trigger lists, and feature flags. DMA and IRQ buffer paths differ significantly and can diverge in timestamping, scan byte handling, and overrun recovery. H7/MP calibration and power-down sequencing are order-sensitive. Internal channels require minimum sample times and, for VREFINT, valid NVMEM calibration. `read_raw(PROCESSED)` divides by the raw VREFINT result, so a zero sample would be hazardous. Buffer restart on resume depends on rebuilding scan mode before postenabling.

## Test and Build Signals

Build with STM32 ADC core, IIO buffers/triggers, DMAEngine, PM runtime, NVMEM, debugfs, and timer/LPTIM trigger helpers. Runtime tests should cover direct reads, VREFINT processed reads, scale and offset for single-ended and differential channels, oversampling read/write and available lists, trigger polarity, valid and invalid hardware triggers, DMA and non-DMA buffered scans, overrun handling, channel parsing in generic and legacy firmware formats, H7/MP calibration save/restore, internal-channel enable/disable, runtime autosuspend, and suspend/resume with active buffers.
